## What?

[*Inkscape*](https://inkscape.org/) is a good and free alternative for creating vector graphics. Inkscape's default format is SVG, but after exporting to PDF, such pictures can be inserted into LaTeX the usual way with `\includegraphics[..]{..}`.

An interesting option is automatically replacing text within the graphic with LaTeX. This way, the **same (TeX) fonts** as in the body text and replaced **mathematical elements** are used in the finished graphic.

## How?

Download and install the latest version of [Inkscape](https://inkscape.org/) and generate your desired image.

The original Inkscape graphic, e.g., `inkscape-template.svg`, contains text that LaTeX should replace, such as mathematical expressions.

| <img src="images/inkscape-original.png" alt="The original Inkscape image with text that is to be replaced." width="600"> |
| :----------------------------------------------------------: |
| **The original image created in Inkscape. The font and mathematical expressions will be replaced later.** |

To export a file that can be included in LaTeX, call *Save a Copy...* (as PDF) in Inkscape and use the following settings:

| <img src="images/inkscape-pdf-save-screenshot.png" alt="The settings for exporting a PDF file in Inkscape." width="300"> |
| :----------------------------------------------------------: |
|    **The settings for exporting a PDF file in Inkscape.**    |

This generates the following two files (note that _both_ files are required):

* `inkscape-template.pdf`: a PDF file of the graphic without text, 
* `inkscape-template.pdf_tex`: a LaTeX file with all relevant information.

Finally, include the image in your document with `\input{images/inkscape-template.pdf_tex}`. This will produce the following result:

| <img src="images/inkscape-replaced.png" alt="The image as rendered in LaTeX." width="600"> |
| :----------------------------------------------------------: |
|   **The final image, as displayed in the LaTeX document.**   |

## Where?

Replaced images will occur in your regular chapter documents. Place the two files exported by Inkscape in your `images` folder or create a separate directory if you expect many such files. The original SVG file is not needed when generating the LaTeX document.

## Package Information

Creating images with Inkscape does not require any additional LaTeX packages.
More details can be found in [this document](http://mirrors.ctan.org/info/svg-inkscape/InkscapePDFLaTeX.pdf).

## Supplemental Materials

Try out this feature in a sample document on Overleaf: <https://www.overleaf.com/read/gvctwpcyrfpm>