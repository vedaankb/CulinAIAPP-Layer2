# ⚠️ Important: Notebook Kernel Restart Required

## Issue
If you see a pickle error like:
```
Can't pickle local object 'CalibrationModel.__init__.<locals>.<lambda>'
```

This means the notebook kernel is using **cached old code** that had lambda functions.

## Solution
**Restart the kernel** to pick up the fixed code:

1. In Jupyter: **Kernel → Restart Kernel**
2. Then re-run Cell 24 (Training cell)

The code has been fixed to use picklable helper functions instead of lambdas.

## Verification
The fix is verified in the source code:
- ✅ `_defaultdict_list()` helper function (picklable)
- ✅ `_defaultdict_int()` helper function (picklable)
- ✅ No lambda functions in `CalibrationModel.__init__()`
- ✅ Pickle tests pass

## After Restart
Once you restart the kernel and re-run the training cell:
- ✅ Model will train successfully
- ✅ Model will save to `layer2/trained_model.pkl`
- ✅ Test cell will load the model correctly

**The code is fixed - just need to restart the kernel!** 🔄
