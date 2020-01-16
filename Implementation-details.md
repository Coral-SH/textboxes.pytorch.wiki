TextBoxes is trained with 300*300 images using stochastic gradient decent(SGD). Momentum and weight decay are set to `0.9` and `5e-4` respectively. Learning rate is initially set to `1e-3`, and decayed to `1e-4` after `40k` training iterations. On all the datasets except SVT, first train TextBoxes on SynthText for 50k iterations, then finetune it on ICDAR 2013 training dataset for 2k iterations.

All training images are aummented online with random crop and filp, following the cheme in SSD paper. 

Text recognition is performed with a pre-trained CRNN model.
