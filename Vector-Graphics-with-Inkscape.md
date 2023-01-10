With [Inkscape](https://inkscape.org/) it is possible to create vector graphics very simply. The basic format of Inkscape is SVG, but after exporting to PDF, such graphics can be created as usual with Inkscape's basic format is SVG, but after exporting as PDF, such graphics can be inserted into LaTeX as usual with `\includegraphics[..]{..}`.

An interesting option is automatically replacing text within the graphic with LaTeX. This way, in the finished graphic, the same fonts as in the body text and replace mathematical elements are replaced accordingly. The images below show an example of this:

* The original Inkscape graphic `images/inkscape-template.svg` contains texts which should be replaced by LaTeX afterwards.
* With the help of _Save a Copy..._ (as PDF) in Inkscape and the settings as in the third image the following two files are created
  * `inkscape-template.pdf`: a PDF file of the graphic without texts, 
  * `inkscape-template.pdf_tex`: a LaTeX file with all relevant information.

Finally, the inclusion of the graphic in the document is done with `\input{images/inkscape-template.pdf_tex}` with the result shown in the third image.