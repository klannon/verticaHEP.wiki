
Using local disk (tmpscratch) instead of HDFS resulted in ~1.5x increase in speed of ROOT code.

Using SetBranchStatus("*",0) and only activating the necessary branches resulted in ~2x increase of speed of ROOT.