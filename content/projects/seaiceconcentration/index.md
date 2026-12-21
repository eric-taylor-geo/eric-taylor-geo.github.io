---
title: "Deep Learning for Sea Ice Concentration"
date: 2026-02-09
tags: ["Python", "PyTorch"]
author: "Eric Taylor"
description: "An exercise in Python packaging using a PyTorch U-Net to estimate sea ice concentration from satellite radar imagery."
summary: "A small project to practise packaging a PyTorch model. I used a U-Net to estimate sea ice concentration from satellite radar images."
cover:
    image: "readme.jpg"
    alt: "Reference and predicted sea ice concentration for one Arctic scene"
    relative: true
showToc: true
editPost:
    URL: "https://github.com/eric-taylor-geo/sea-ice"
    Text: "GitHub"
disableAnchoredHeadings: false

---

<div style="
  background-color: #f7f8fa;
  border-radius: 8px;
  padding: 16px 24px;
  margin: 20px 0;
  color: #424b5e;
  font-size: 18px;
  line-height: 1.65;
">
  <strong style="color: #3a85ed;">TL;DR:</strong>
  &nbsp; A little project to practise packaging a PyTorch model. I trained a U-Net on eight satellite images to predict sea ice concentration and tested it on two. The plots below are a quick sanity check. I wouldn’t draw any scientific conclusions from them.
</div>


## Using the package

I split the code for loading data, building the model, making predictions and plotting the results into separate modules. You can install them together from [GitHub](https://github.com/eric-taylor-geo/sea-ice).

<div style="
  background:#f7f7f7;
  border-left:4px solid #b07e4c;
  border-top-right-radius:10px;
  border-bottom-right-radius:10px;
">

```bash
git clone https://github.com/eric-taylor-geo/sea-ice.git
cd sea-ice
python -m pip install .
```
</div>

The weights and example data are separate downloads. The [README](https://github.com/eric-taylor-geo/sea-ice#installation-instructions) links to both. The example below assumes the notebook is in a directory containing `seaice_weights/` and `seaice_data/`.

First, load the trained U-Net.

**In [1]:**
<div style="
  background:#f7f7f7;
  border-left:4px solid #4c72b0;
  border-top-right-radius:10px;
  border-bottom-right-radius:10px;
">

```python
import seaice
from seaice.models.utils import get_model

model = get_model("unet", load_weights=True)
```
</div>

**Out [1]:**
```
Loaded weights for unet from seaice_weights/unet.pth
```

Then load a scene and its reference map, run the model and plot the two maps side by side.

**In [2]:**
<div style="
  background:#f7f7f7;
  border-left:4px solid #4c72b0;
  border-top-right-radius:10px;
  border-bottom-right-radius:10px;
">

```python
from seaice.data.data import load_x_y
from seaice.predict.sliding_window import predict_sliding_window
from seaice.visualisation import plot_prediction

x_path = "seaice_data/test/X/20201013T080448_dmi_prep.nc"
y_path = "seaice_data/test/Y/20201013T080448_dmi_prep_reference.nc"

scene, target = load_x_y(x_path, y_path)
pred = predict_sliding_window(model, scene, stride=64)

plot_prediction(scene, target, pred)
```
</div>

**Out [2]:**
<div align="center">
<figure style="position: relative; display: inline-block; margin: 0; border-radius: 12px; overflow: hidden;">
  <img src="test.jpg" draggable=false alt="Reference sea ice concentration and the continuous U-Net prediction for one held-out scene" style="display: block; width: 100%; height: auto; border-radius: 12px;">
</figure>
</div>

## Data

I didn’t particularly fancy downloading over 200 GB of satellite imagery onto my laptop only to upload it all again to Google Colab. So, of the 513 labelled scenes in the AI4Arctic Sea Ice Challenge dataset (<a href="#Buus-Hinkler">Buus-Hinkler et al., 2022</a>), I picked ten.

I used eight for training and kept two aside for testing. Each scene is roughly $5000 \times 5000$ pixels at 80 m resolution.

Each scene has two synthetic aperture radar (SAR) channels, HH and HV. Both use a horizontally polarised transmitted signal. The receiver measures the horizontally polarised return in HH and the vertically polarised return in HV.

The reference map records sea ice concentration in steps of ten percentage points. A value of 0 means open water, 5 means 50% ice cover and 10 means complete ice cover. Land and missing data are coded as 255.

<div align="center">
<figure style="position: relative; display: inline-block; margin: 0; border-radius: 12px; overflow: hidden;">
  <img src="data_dist.png" draggable=false alt="Distributions of the two radar channels and the sea ice concentration labels" style="display: block; width: 100%; height: auto; border-radius: 12px;">
</figure>
</div>

I left the radar values as they were and divided the concentration labels by ten. The U-Net predicts a continuous value between 0 and 1, so I treated this as a regression problem.

For training, I sampled 500 random $128 \times 128$ patches from each of the eight scenes. I only kept patches with at least 90% valid ocean pixels, including ice-covered ocean. That still leaves the occasional bit of land in a patch, which matters when calculating the loss.

## Model

I used a fairly standard U-Net (<a href="#Ronneberger">Ronneberger et al., 2015</a>). The encoder takes the two radar channels and works through four levels with 64, 128, 256 and 512 channels, followed by a bottleneck with 1,024 channels.

Each level uses two $3 \times 3$ convolutions, each followed by group normalisation (16 groups) and a ReLU. I used $2 \times 2$ max pooling on the way down and $2 \times 2$ transposed convolutions on the way up. At each step in the decoder, I concatenated the upsampled features with those from the corresponding encoder level. A final $1 \times 1$ convolution and sigmoid give one concentration estimate per pixel.

### Masking out land

Dividing the labels by ten also turns the no-data value of 255 into 25.5. You can imagine what a few pixels with a target of 25.5 would do to the mean squared error of a model whose predictions can’t exceed 1.

I used a mask $m$ to give those pixels zero weight. For valid ocean pixels, $m=1$. Everywhere else, $m=0$.

$$
\mathcal{L}=\frac{\sum_{i} m_i (\hat{y}_i - y_i)^2}{\sum_i m_i + \varepsilon} 
$$

Here, $i$ runs over all pixels in the batch and $\varepsilon$ is a small constant to avoid division by zero.

## Predicting a whole scene

I trained the U-Net on $128 \times 128$ patches, so I wrote `predict_sliding_window` to split each test image into patches of the same size.

With a stride of 64 pixels, neighbouring patches overlap by half their width. A pixel in the overlap gets several predictions. I used a 2D Hann window to give more weight to predictions near the centre of each patch, where the model can see more of the surrounding pixels.

I later realised that, as the network is fully convolutional, the input dimensions at inference aren't restricted to those used during training. Provided the entire scene fits in memory, we can process it in a single forward pass, padding the spatial dimensions to multiples of 16 where necessary (for the pooling steps).

In a single pass there’s nothing to stitch together, so there’s no need for the Hann window. The example above still uses overlapping patches (useful if you’re short on GPU memory).

## How did it do?

For comparison with the reference map, I rounded each prediction to the nearest ten percentage points.

<div align="center">
<figure style="position: relative; display: inline-block; margin: 0; border-radius: 12px; overflow: hidden;">
  <img src="test_round.jpg" draggable=false alt="Reference map and predictions rounded to the nearest ten percentage points for the same scene" style="display: block; width: 100%; height: auto; border-radius: 12px;">
</figure>
</div>

<sup>I should have discretised the colour bar too, sorry!</sup>

<div align="center">
<figure style="position: relative; display: inline-block; margin: 0; border-radius: 12px; overflow: hidden;">
  <img src="cm.jpg" draggable=false alt="Row-normalised confusion matrix. Of the pixels labelled 10% ice, roughly 40% were predicted as open water and 30% as 10% ice." style="display: block; width: 60%; height: auto; border-radius: 12px;">
</figure>
</div>

In the confusion matrix above, each row corresponds to a sea ice concentration in the reference data and each column to a rounded prediction. I normalised each row separately as otherwise open water dominates the plot.

There’s a fairly clear diagonal, although it gets quite broad in the middle. For pixels labelled as 100% ice, roughly 90% of predictions fall into either the 90% or 100% bin. For pixels labelled as 50% ice, the predictions are spread fairly evenly from 30% to 70%.

If I ever get round to downloading and training on the other 503 scenes, I'd like to see how well the model performs!

## References

<div id="references" style="text-indent:-2em; padding-left:2em;">

<p id="Buus-Hinkler">Buus-Hinkler, Jørgen; Wulf, Tore; Stokholm, Andreas Rønne; Korosov, Anton; Saldo, Roberto; Pedersen, Leif Toudal; et al. (2022). AI4Arctic Sea Ice Challenge Dataset. Technical University of Denmark. Collection. https://doi.org/10.11583/DTU.c.6244065.v2.</p>

<p id="Ronneberger">Ronneberger, O., Fischer, P. and Brox, T. (2015) U-Net: Convolutional Networks for Biomedical Image Segmentation. arXiv preprint arXiv:1505.04597. Available at: https://arxiv.org/abs/1505.04597.</p>



</div>

<script>
(function () {
  const OFFSET = 80;            // adjust for fixed header height
  const HIGHLIGHT_MS = 1800;    // how long the highlight lasts
  const COLOR = '#fff6a5';      // highlight color

  function highlight(id) {
    if (!id) return;
    const el = document.getElementById(id);
    if (!el) return;

    // scroll with offset (instead of relying on :target or scroll-margin)
    const y = window.pageYOffset + el.getBoundingClientRect().top - OFFSET;
    window.scrollTo({ top: y, behavior: 'smooth' });

    // apply a transient background highlight (retriggerable)
    el.style.transition = 'background-color 0.6s';
    el.style.backgroundColor = COLOR;
    void el.offsetWidth; // reflow to allow rapid re-highlighting
    setTimeout(() => { el.style.backgroundColor = 'transparent'; }, HIGHLIGHT_MS);
  }

  function highlightFromHash() { highlight(location.hash.slice(1)); }

  // Initial load (when URL already has #id)
  window.addEventListener('DOMContentLoaded', highlightFromHash);

  // When the hash actually changes
  window.addEventListener('hashchange', highlightFromHash);

  // Also handle clicks where the hash stays the same (no hashchange event)
  document.addEventListener('click', function (e) {
    const a = e.target.closest('a[href^="#"]');
    if (!a) return;
    const id = a.getAttribute('href').slice(1);
    if (!id) return;

    // Let the browser handle default link semantics, then force highlight + offset
    requestAnimationFrame(() => {
      // Optionally keep URL in sync without reloading
      try { history.replaceState(null, '', '#' + id); } catch (_) {}
      highlight(id);
    });
  });
})();
</script>
