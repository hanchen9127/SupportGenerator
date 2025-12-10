# Support Generator for 3D Printing

## Description
A lightweight tool for automatically generating support structures for 3D printing models.  
Currently supports **STL** (Stereolithography) and **SLC** (Slice Contour) file formats, using specialized algorithms tailored to each format.

## Features
- Automatic detection of input file type (`.stl` or `.slc`)
- Dedicated processing pipelines:
  - `stl_main()` – optimized support generation for STL meshes
  - `slc_main()` – slice-based support generation for SLC contours
- Simple CLI interface with interactive file path input
- Robust error handling of invalid inputs
- Fully tested with pytest

## How to run
### Install dependencies using **Poetry**:
``` 
poetry install 
```

### To run the program using **Poetry**:
``` 
poetry run combined 
```

The script will prompt you to enter a file path. 
You need to provide a valid STL or SLC file.
The program will continue to run until you input a valid file.

### To run tests:
```
poetry run pytest 
```

## License
This project is developed as part of the ASIGA collaboration at the University of Sydney.
It is licensed under the MIT License – see the LICENSE file for details.
