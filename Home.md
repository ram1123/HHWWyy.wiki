Steps:

1. Get trees with more variables (Two sets)
   1. First set without any systematics (for DNN training)
   2. Second set with systematics for DNN evaluation and further processing. This we need only for signal, data and single Higgs sample.
   3. For both sets need to check and remove if there is any duplicate trees. For not we always see duplicates.
2. Train DNN
3. DNN Evaluation
4. Categorisation:
   1. Smoothing
   2. optimisation of categories.
5. Once we get the optimised bin boundaries need to get the categorised root file for limit calculation.
   1. get the categorised root file.
6. Limit computation.


---

### First step: More vars

https://github.com/ram1123/WWZZ_Signal_Addition

To run the macro:

```bash
root -l -b -q ReRunFHJetSelection.C
# or
root -l -b -q ReRunFHJetSelection.C\(\"/eos/user/a/atishelm/ntuples/HHWWgg_flashgg/January_2021_Production/2017/Data_Trees/Data_2017.root\"\)
```

One can provide following information while running:

```c++
void ReRunFHJetSelection(
    TString inputFile1 = "./GluGluToHHTo2G4Q_node_cHHH1_2017.root",
    TString OutPutPath = "./",
    TString PrefixOutPutRootFileName = "",
    bool WithSyst = true,
    bool ifDNN = false
    )
```

For long jobs, submit the condor jobs:

```bash
python condor_script.py
```

Before running update the input and output directories in the `condor_script.py`.

### Second step: DNN Training

https://github.com/ram1123/HHWWyy/tree/FHWWgg_devMarch21

### Third step: DNN Evaluation

https://github.com/ram1123/DNN_Evaluation

```
cd DNN_Evaluation/Evaluation
cmsenv
# For interactive run
Evaluate_WWggDNN python/Evaluate_WWggDNN.py
# Condor job
python condor_script.py 
```

### Fourth step: Categorisation

https://github.com/ram1123/DNN_Evaluation

```bash
cd DNN_Evaluation/Evaluation/scripts/
cmsenv
python smooth_DNN.py -d /eos/user/b/bmarzocc/HHWWgg/January_2021_Production/HHWWyyDNN_binary_withHgg_noNegWeights_BalanceYields_allBkgs_LOSignals_noPtOverM/ --min 0.1 --max 1.-n 30 -r 115 -R 135
python smooth_DNN_Condor.py -d /eos/user/b/bmarzocc/HHWWgg/January_2021_Production/HHWWyyDNN_binary_withHgg_noNegWeights_BalanceYields_allBkgs_LOSignals_noPtOverM/ --min 0.1 --max 1. -r 115 -R 135 -n 1 #Condor
python optimizeCategories.py -d /eos/user/b/bmarzocc/HHWWgg/January_2021_Production/HHWWyyDNN_binary_withHgg_noNegWeights_BalanceYields_allBkgs_LOSignals_noPtOverM/ -n 30 -c 2 --massMin 115 --massMax 135 -s 1 -w 1
python optimizeCategories_Condor.py -d /eos/user/b/bmarzocc/HHWWgg/January_2021_Production/HHWWyyDNN_binary_withHgg_noNegWeights_BalanceYields_allBkgs_LOSignals_noPtOverM/ --massMin 115 --massMax 135 -n 1 #Condor
python Significance_plots.py -d /eos/user/b/bmarzocc/HHWWgg/January_2021_Production/HHWWyyDNN_binary_withHgg_noNegWeights_BalanceYields_allBkgs_LOSignals_noPtOverM/ -s 1 -w 1 
```

### Fifth step: Get Categorised root file

- Main script:

   https://github.com/ram1123/flashggFinalFit/blob/dev_fggfinalfits_lite_Abe/CategorizeTrees_v2.py
   https://github.com/ram1123/flashggFinalFit/blob/dev_fggfinalfits_lite_Abe/CategorizeTrees.py

- condor script:

   https://github.com/ram1123/flashggFinalFit/blob/dev_fggfinalfits_lite_Abe/CategorizeTrees_Condor.py

### Sixth step: Limit computation

https://github.com/ram1123/flashggFinalFit/tree/dev_fggfinalfits_lite_Abe