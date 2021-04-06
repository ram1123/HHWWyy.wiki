Steps:

1. First Step: Training the DNN. [train-BinaryDNN.py](https://github.com/ram1123/HHWWyy/blob/FHWWgg_devMarch21/train-BinaryDNN.py)
2. Append the `DNN-Score` branch each signal and background root file. [run_network_evaluation.py](https://github.com/ram1123/HHWWyy/blob/FHWWgg_devMarch21/application/run_network_evaluation.py)
3. Run smoothing and categorisation [DNN_Evaluation](https://github.com/ram1123/DNN_Evaluation/tree/FH_dev/Evaluation/scripts)
   1. smoothing: [smooth_DNN.py](https://github.com/ram1123/DNN_Evaluation/blob/FH_dev/Evaluation/scripts/smooth_DNN.py)
   2. Optimisation of categories: [optimizeCategories.py](https://github.com/ram1123/DNN_Evaluation/blob/FH_dev/Evaluation/scripts/optimizeCategories.py)
   3. Get final root file after fixing categorisation from previous step. [flashggFinalFit/CategorizeTrees.py](https://github.com/ram1123/flashggFinalFit/blob/dev_fggfinalfits_lite_Abe/CategorizeTrees.py)

Three different GitHub repository is used for this:

1. Step 1 & 2: https://github.com/ram1123/HHWWyy 
2. Step 3.1 & 3.2: https://github.com/ram1123/DNN_Evaluation
3. Step 3.3: https://github.com/ram1123/flashggFinalFit/tree/dev_fggfinalfits_lite_Abe