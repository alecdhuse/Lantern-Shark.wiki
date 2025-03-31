# TIFF File Carving
Apple macOS devices include a feature that enables users to print any content as a PDF file. This feature utilizes Quartz to generate the PDF output. In these PDF files, embedded images are saved as TIFF files. Lantern-Shark will attempt to extract these images and list them as file components. However, due to the way the data is 'printed' to the PDF, these images will not retain any metadata from the original images. See the references below for more details.

## References
* [How to Convert CCITT data to TIFF image (Tutorial)](https://blog.idrsolutions.com/ccitt-encoding-in-pdf-files-converting-pdf-ccitt-data-into-a-tiff/)
* https://blog.idrsolutions.com/what-are-iccbased-colorspaces-in-pdf-files/
