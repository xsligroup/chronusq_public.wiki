
# Under Construction!

This wiki page outlines the anatomy of the ChronusQ input file
and provides a list of the current features and associated keywords

# Anatomy of the ChronusQ Input File

The format of the ChronusQ input file loosely follows the INI file format
commonly used in UNIX style configuration files. As the input file parser
has been written by the ChronusQ developers, the adherence to the INI
format is not strict, and users should use with caution. It is suggested that
the user does not stray far from the format shown in this page and in the
Examples page.

Section entries may be generally be expressed as

    [Section]
    var1 = value1
    var2 = value2
    multilinevar1:
      line1
      line2
      line3

<br>
<br>
<br>

## The MOLECULE Section

The MOLECULE input section specifies the molecular information: such as
geometry, (approxmiate) spin multiplicity, etc. The MOLECULE section is
a required section for all ChronusQ jobs and has the following required
keywords:

<table>
   <tr>
     <th> Keyword </th> 
     <th> Type </th>
     <th> Description </th> 
   </tr>
   <tr>
     <td> CHARGE </td>
     <td> Signed Integer </td>
     <td> Overall molecular charge (in electrons) </td>
   </tr>
   <tr>
     <td> MULT </td>
     <td> Unsigned Integer </td>
     <td> Approximate spin multiplicity  </td>
   </tr>
   <tr>
     <td> GEOM </td>
     <td> Multiline String </td>
     <td> Geometry Specification (in Bohr)  </td>
   </tr>
</table>

<br>
Example molecular specification

    [Molecule]
    charge = CHARGE
    mult = MULTIPLICITY
    geom:
      ATOM1  A1_X A1_Y A1_Z
      ATOM2  A2_X A2_Y A2_Z
      ATOM3  A3_X A3_Y A3_Z

<br><br>

## The BASIS Section

The BASIS section handles the basis set specification for the ChronusQ job. The BASIS
section is a required section for all ChronusQ jobs and has the following required
keywords
<table>
   <tr>
     <th> Keyword </th> 
     <th> Type </th>
     <th> Description </th> 
   </tr>
   <tr>
     <td> BASIS </td>
     <td> String </td>
     <td> Basis set keyword </td>
   </tr>
</table>

Currently, ChronusQ only supports basis specifications through keywords. Further, it is not currently possible
to specify multiple basis sets for different atoms. If either of these features are important for your usage of ChronusQ, please open a GitHub issue.

