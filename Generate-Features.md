This wiki provides details about using Generate_Features.py script.

### **Required Dependencies**
`1. Python 2.x`  
`2. repDNA package` - This python package generates k-mer features.  
* Installation instructions - http://bioinformatics.hitsz.edu.cn/repDNA/download  
* Note: Copy repDNA folder in the same folder as the Generate_Features.py script.    

`3. RNAfold` - Calculate minimum free energy secondary structures and partition function of RNAs
* Installation instruction: https://www.tbi.univie.ac.at/RNA/#download

### **Script Parameters**
* positiveSet=  text file containing phasiRNA sequences (e.g."Pos.txt")
* negativeSet= text file containing other sRNA sequences (e.g."Neg.txt")
### **Running the script**
`python Generate_Features.py`

### **Output File**
* Features.csv