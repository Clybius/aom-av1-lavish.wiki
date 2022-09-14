### Overview of custom parameters and arguments

* dq-modulate = Takes arguments (0..(1)). 0 will enable a switch in the aomenc code to utilize **variance deltaq** for deltaq-mode 2.
* delta-qindex-mult = Takes arguments (1..(100)..1000). A simple multiplier of tpl-strength-pos/neg. Can be used to increase deltaq strength/quantization changes.
  1. -pos = Takes arguments (0..1000). A multiplier of upwards quantization (making parts lower quality,) can be used to increase/decrease the amount of reduced bits in stationary and moving out-of-frame objects when using deltaq.
  2. -neg = Takes arguments (0..1000). A multiplier of downwards quantization (making parts higher quality,) can be used to increase/decrease extra allocated bits to regions that are in-frame depending on importance in the frame.
* vmaf-motion-mult = Takes arguments (1..(100)..1000). A multiplier of the vmaf motion delta qindex (allocating more bits to objects in motion,) preferably used to increase the bitrate to objects in motion. Only available when using any of the vmaf tunes.
* ssim-rd-mult = Takes arguments (1..(100)..1000). A multiplier of the ssim_rdmult factor in aomenc. Can be used to raise or reduce the effects of extra SSIM RD tuning when using tune=ssim|ipq|ipq_vmaf_psy. (Mostly untested param, feel free to experiment.)
* luma-bias = Takes arguments (0..(1)). Adds an energy bias depending on the content's luminance. It is recommended to keep this parameter untouched for fidelity purposes.
* chroma-q-offset-u/v = Takes arguments (-63..(0)..63). Change from default of 0 to override the automatic adjustment based on subsampling (-2 for 4:2:0, -1 4:2:2, 2 for 4:4:4)

## Preferred params to start with for tuning:
* delta-qindex-mult = Commonly weakened when certain regions are visibly low quality in comparison to the rest of the objects in frame. Commonly raised in bit-starved scenarios to obtain higher perceivable quality.
* vmaf-motion-mult = Rather sensitive multiplier. Recommended to lower/raise by no more than 50 or so from the default of 100 (1.0x), depending on if you want more bits allocated to objects in motion.

## "Where should I begin tuning for higher fidelity?"
### DeltaQ Tuning
This is where subjective things come into play. If you're noticing artifacts or visibly low framerate in certain regions of video that aren't in frame for long (or when people are moving behind an object,) you can _reduce tpl-strength-pos_ from the default of 100 to reduce the increase in quantizer for that region.
If you're using a mode such as variance DQ2 (deltaq-mode=2 with dq-modulate=0,) it may help to reduce the tpl-strength-neg to reduce bitrate, and in turn, you can reduce cq-level (higher overall quality) to make the overall quality a bit more consistent.

## "Where should I begin tuning for low-bitrate?"
From personal experience(!), I recommend using wavelet deltaq (stock deltaq 2) along with a raised TPL-Strength, and a increased vmaf-motion-mult.

! Any recommendation may not be optimal depending on your source. Nobody else is likely to have not encoded anything you're currently encoding, and best results can be achieved from trial, error, and memorization of how each setting affects what.

Happy encoding!