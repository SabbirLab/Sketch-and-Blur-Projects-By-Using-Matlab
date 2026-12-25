![Selective image blur • Image processing](./cover.svg)

**MATLAB · Image Processing Toolbox**

Compare two ways of transforming a photograph. One converts it to a binary image. The other keeps the subject sharp and applies a Gaussian blur to the background.

[Report](simulation%20final%20report.docx) · [Example photo](Sabbir.jpg) · [Saved mask](subjectMask.mat)

## Choose an experiment

| Script | What to expect |
|---|---|
| [binary_image.m](binary_image.m) | Displays the input and a two-tone version side by side. |
| [photo_blur.m](photo_blur.m) | Draw a freehand outline, then blend the original subject with a filtered background. |
| [experiment.m](experiment.m) | Uses a grayscale threshold to generate a mask. Supply `uiu.jpg` or change the input filename first. |

Run the scripts from the project folder. **Work on a copy** of `subjectMask.mat` because the freehand step overwrites it. Inspect the subject’s outline to see where the mask includes background pixels.

---

[**Sabbir Ahmed**](https://github.com/SabbirLab)　/　[Portfolio](https://sabbirlab.github.io/portfolio/)　/　[Interactive lab](https://sabbirlab.github.io/portfolio/#lab)
