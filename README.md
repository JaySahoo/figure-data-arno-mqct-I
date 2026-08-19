# figure-data-arno-mqct-I
Numerical datasets in ASCII format for "Mixed Quantum/Classical Theory for Fine-Structure Inelastic Transitions in the Scattering of 2Π Molecule with Structureless Target". Provided to ensure full reproducibility of the analyses and figures presented in the paper. The data represent those used in the figures of main article. Each directory in this repository contain data used in a specific figure and are named according the figure number.

## Data Format & Units

* **Format:** Plain-text ASCII (`.txt`), space-delimited columns.
* **Energy Units:** Collision energies are provided in cm⁻¹.
* **Cross Section Units:** Given in Å² (or atomic units, $a_0^2$).
* **Headers:** Comment lines starting with `#` indicate the Quantum numbers/states.

## Usage
These data files are intended for benchmarking and verification purposes. They can be read using standard scientific computing libraries such as NumPy (np.loadtxt) or standard input/output streams in languages like Python, Fortran, or C++.
