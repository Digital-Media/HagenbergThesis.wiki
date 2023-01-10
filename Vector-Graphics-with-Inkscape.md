[Inkscape](https://inkscape.org/) is a good and free alternative for creating vector graphics. Inkscape's default format is SVG, but after exporting to PDF, such pictures can be inserted into LaTeX the usual way with `\includegraphics[..]{..}`.

An interesting option is automatically replacing text within the graphic with LaTeX. This way, the same fonts as in the body text and replaced mathematical elements are used in the finished graphic. The images below show an example of this.

The original Inkscape graphic, e.g., `inkscape-template.svg` contains texts that LaTeX, in the process, should replace.

| <img src="images/inkscape-original.png" alt="The original Inkscape image with text that is to be replaced." width="800"> |
| :----------------------------------------------------------: |
| **`inkscape-template.svg`: The original image created in Inkscape. The font and mathematical expressions will be replaced later.** |

To export a file that can be included in LaTeX, call_Save a Copy..._ (as PDF) in Inkscape and use the following settings:

| <img src="images/inkscape-pdf-save-screenshot.png" alt="The settings for exporting a PDF file in Inkscape." width="300"> |
| :----------------------------------------------------------: |
|    **The settings for exporting a PDF file in Inkscape.**    |

This generates the following two files:

* `inkscape-template.pdf`: a PDF file of the graphic without text, 
* `inkscape-template.pdf_tex`: a LaTeX file with all relevant information.

Finally, include the image in your document with `\input{inkscape-template.pdf_tex}`. This will produce the following result:

| <img src="images/inkscape-replaced.png" alt="The image as rendered in LaTeX." width="800"> |
| :----------------------------------------------------------: |
|   **The final image as displayed in the LaTeX document.**    |