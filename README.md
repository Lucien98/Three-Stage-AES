# Three-Stage-AES
This repository is forked from [Three-Stage-AES](Three-Stage-AES).

As the original repository lacked a README, we've added one here to help with documentation and usability.

## Installing Dependencies

First, install `make`, `yosys`, `verilator`.
```bash
sudo apt update
sudo apt install -y make yosys verilator
```

Install `sv2v`:
```bash
curl  -sSL https://get.haskellstack.org/ | sh
git clone https://github.com/zachjs/sv2v.git
cd sv2v
stack install

export PATH=$HOME/.local/bin:$PATH # add this line to ~/.bashrc and source it
```

## Synthesis of the S-Box

The data in the following tables are synthesized by:

  - Yosys 0.33 (git sha1 2584903a060)
  - sv2v v0.0.13-2-g380c2b9

### Three Stage S-Box

**(3, NEW_DESIGN, HPC3)**

To get the area data for the three-stage aes S-Box in the paper [Efficient and Composable Masked AES S-Box Designs Using Optimized Inverters](https://tches.iacr.org/index.php/TCHES/article/view/11942), run 
```bash
make syn_masked_aes_sbox_fwd NUM_SHARES=2
make syn_masked_aes_sbox_fwd NUM_SHARES=3
make syn_masked_aes_sbox_fwd NUM_SHARES=4
make syn_masked_aes_sbox_fwd NUM_SHARES=5
python get_stats.py syn/syn_masked_aes_sbox_fwd in_random
```

| #random | area.wo (GE) | area.w (GE) |
|---------|--------------|-------------|
|  32     | 1863.3       | 3124.1      |
|  96     | 4174.7       | 7957.1      |
| 192     | 7322.7       | 14887.5     |
| 320     | 11394.7      | 24002.7     |


**(3, NEW_DESIGN, HPC1)**

The following design might replace some HPC3.1 with HPC in the 3-cycle latency design. 
However, I am curious that why it has more randomness consumption.

```bash
make syn_masked_aes_sbox_fwd STAGE_TYPE=HPC1 NUM_SHARES=2
make syn_masked_aes_sbox_fwd STAGE_TYPE=HPC1 NUM_SHARES=3
make syn_masked_aes_sbox_fwd STAGE_TYPE=HPC1 NUM_SHARES=4
make syn_masked_aes_sbox_fwd STAGE_TYPE=HPC1 NUM_SHARES=5
python get_stats.py syn/syn_masked_aes_sbox_fwd in_random
```

| #random | area.wo (GE) | area.w (GE) |
|---------|--------------|-------------|
|    34   |  1905.7      | 3245.3      |
|   106   |  4239.7      | 8416.1      |
|   212   |  7358.0      |15710.8      |
|   340   | 11313.7      |24709.7      |


### Four Stage S-Box

**(4, CANRIGHT_DESIGN, HPC1)**

```bash
make syn_masked_aes_sbox_fwd LATENCY=4 INVERTER_TYPE=CANRIGHT_DESIGN STAGE_TYPE=HPC1 NUM_SHARES=2
make syn_masked_aes_sbox_fwd LATENCY=4 INVERTER_TYPE=CANRIGHT_DESIGN STAGE_TYPE=HPC1 NUM_SHARES=3
make syn_masked_aes_sbox_fwd LATENCY=4 INVERTER_TYPE=CANRIGHT_DESIGN STAGE_TYPE=HPC1 NUM_SHARES=4
make syn_masked_aes_sbox_fwd LATENCY=4 INVERTER_TYPE=CANRIGHT_DESIGN STAGE_TYPE=HPC1 NUM_SHARES=5
python get_stats.py syn/syn_masked_aes_sbox_fwd in_random
```

| #random | area.wo (GE) | area.w (GE) |
|---------|--------------|-------------|
|    29   |  1777.7      | 2920.3      |
|    96   |  3878.7      | 7661.1      |
|   192   |  6557.7      |14122.5      |
|   300   |  9834.0      |21654.0      |


From the arguments of `make`, the following commands get the results corresponding to a masked AES S-Box using Canright's decomposition. However the synthesis results are most similar to the new $GF_2^8$ Inverter Mixed HPC1 and HPC3.1 (Section 3.1) in the paper, which uses Hadžić's decomposition.

**(4, CANRIGHT_DESIGN, HPC3)**

```bash
make syn_masked_aes_sbox_fwd LATENCY=4 INVERTER_TYPE=CANRIGHT_DESIGN STAGE_TYPE=HPC3 NUM_SHARES=2
make syn_masked_aes_sbox_fwd LATENCY=4 INVERTER_TYPE=CANRIGHT_DESIGN STAGE_TYPE=HPC3 NUM_SHARES=3
make syn_masked_aes_sbox_fwd LATENCY=4 INVERTER_TYPE=CANRIGHT_DESIGN STAGE_TYPE=HPC3 NUM_SHARES=4
make syn_masked_aes_sbox_fwd LATENCY=4 INVERTER_TYPE=CANRIGHT_DESIGN STAGE_TYPE=HPC3 NUM_SHARES=5
python get_stats.py syn/syn_masked_aes_sbox_fwd in_random
```

Results:

| #random | area.wo (GE) | area.w (GE) |
|---------|--------------|-------------|
|    29   |  1845.3      | 2987.9      |
|    92   |  4005.0      | 7629.8      |
|   184   |  6834.0      |14083.6      |
|   300   | 10425.7      |22245.7      |

**(4, NEW_DESIGN, HPC1)**

```bash
make syn_masked_aes_sbox_fwd LATENCY=4 INVERTER_TYPE=NEW_DESIGN STAGE_TYPE=HPC1 NUM_SHARES=2
make syn_masked_aes_sbox_fwd LATENCY=4 INVERTER_TYPE=NEW_DESIGN STAGE_TYPE=HPC1 NUM_SHARES=3
make syn_masked_aes_sbox_fwd LATENCY=4 INVERTER_TYPE=NEW_DESIGN STAGE_TYPE=HPC1 NUM_SHARES=4
make syn_masked_aes_sbox_fwd LATENCY=4 INVERTER_TYPE=NEW_DESIGN STAGE_TYPE=HPC1 NUM_SHARES=5
python get_stats.py syn/syn_masked_aes_sbox_fwd in_random
```

Results:

| #random | area.wo (GE) | area.w (GE) |
|---------|--------------|-------------|
|    34   |  1903.0      | 3242.6      |
|    96   |  4133.7      | 7916.1      |
|   192   |  7123.0      |14687.8      |
|   310   | 10897.0      |23111.0      |

