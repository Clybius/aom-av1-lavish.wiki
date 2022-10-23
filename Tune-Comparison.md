| Requirements:  | VMAF | Butteraugli/Libjxl |
|----------------|------|--------------------|
| lavish         |      | X                  |
| lavish_fast    |      |                    |
| lavish_vmaf_rd | X    | X                  |
| omni           |      |                    |

### tune=lavish:
* Utilizes a modified ipq (ssim) curve along with butteraugli to produce an rdmult value in-between the two, weighted towards the modified ipq curve.

### tune=lavish_fast:
* Utilizes a modified ipq (ssim) curve to produce the sharper RD of lavish.

### tune=lavish_vmaf_rd:
* Utilizes a modified ipq (ssim) curve along with VMAF RD to produce an rdmult value in-between the two, weighted towards the VMAF rdmult.

### tune=omni:
* Utilizes another variant of a modified ipq (ssim) curve to produce an rdmult value in-between the two, weighted towards the modified ipq curve. Also sets error_per_bit along with rdmult.