## Input

Main input files that define a simulation are 'setup' with job settings, 'model' with NN parameters, 'basis' with the symmetry functions converting a structure into the NN input, and 'table' with typical chemical element sizes. The atomic structure is read from the 'POSCAR' file that follows the VASP format. 

<table>
  <tr>
    <td></td>
    <td align="center" colspan="2">EVOS</td>
    <td align="center" colspan="4">NNET</td>
    <td align="center"> CELL</td>
  </tr>
  <tr>
    <td align="center"></td>      <td align="center">SEARCH</td> <td align="center">EXAM</td> <td align="center">PARSE</td> <td align="center">TRAIN</td> <td align="center">TEST</td> <td align="center">SIMUL</td> <td align="center">EXAM</td>
  </tr>
  <tr>
    <td
    align="center"><a href="https://github.com/maise-guide/maise/blob/master/bin/setup">setup</td> <td align="center">+</td> <td align="center">+</td> <td align="center">+</td> <td align="center">+</td> <td align="center">+</td> <td align="center">+</td> <td align="center"> </td> 
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/maise-guide/maise/blob/master/bin/table">table</td> <td align="center">+</td> <td align="center"> </td> <td align="center"> </td> <td align="center">+</td> <td align="center"> </td> <td align="center"> </td> <td align="center"> </td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/maise-guide/maise/blob/master/bin/model">model</td> <td align="center"> </td> <td align="center"> </td> <td align="center"> </td> <td align="center">+*</td> <td align="center">+#</td> <td align="center">+#</td> <td align="center"> </td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/maise-guide/maise/blob/master/bin/basis">basis</td> <td align="center"> </td> <td align="center"> </td> <td align="center">+</td> <td align="center">$</td> <td align="center"> </td> <td align="center"> </td> <td align="center"> </td>
  </tr>
  <tr>
    <td colspan="8" class="divider"><hr /></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/atztogo/spglib">SPG</td>   <td align="center"> </td> <td align="center">+</td> <td align="center"> </td> <td align="center"> </td> <td align="center"> </td> <td align="center"> </td> <td align="center">+</td>
  </tr>
  <tr>
    <td align="center"><a href="https://www.gnu.org/software/gsl/">GSL</td>   <td align="center"> </td> <td align="center"> </td> <td align="center"> </td> <td align="center">+</td> <td align="center"> </td> <td align="center">+</td> <td align="center"> </td>
  </tr>
  <tr>
    <td align="left" colspan="8">      *   for stratified training one needs to provide individual models
                                 <br />$  'basis' stored in the parsed directory is appended to 'model' at the end of the training
                                 <br />#  'model' has 'basis' pasted at the end once training is finished</td>
  </tr>
</table>

--- 
The structure examination and manipulation functions are run by calling maise with a flag:

```
maise -flag
```

|Flag| Flag Description|
|:---:|:-|
| rdf|    compute and plot the RDF for POSCAR                             |
| cxc|    compute dot product for POSCAR0 and POSCAR1 using RDF           |
| cmp|    compare RDF, space group, and volume of POSCAR0 and POSCAR1     |
| spg|    convert POSCAR into str.cif, CONV, PRIM                         |
| cif|    convert str.cif into CONV and PRIM                              |
| rot|    rotate  a nanoparticle along eigenvectors of moments of inertia |
| dim|    find    whether POSCAR is periodic (3) or non-periodic (0)      |
| box|    reset   the box size for nanoparticles                          |
| sup|    make    a supercell specified by na x nb x nc                   |
| vol|    compute volume per atom for crystal or nano structures    |


