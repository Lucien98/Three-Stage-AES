# Three-Stage-AES
This repository is forked from [Three-Stage-AES](https://github.com/vedadux/Three-Stage-AES), which corresponds to the TCHES 2025 paper [Efficient and composable masked aes s-box designs using optimized inverters](https://tches.iacr.org/index.php/TCHES/article/view/11942)<sup><a href="#ref1">[1]</a></sup>.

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

## Synthesis of the S-Boxes

The area data in the following tables are synthesized by:

  - Yosys 0.33 (git sha1 2584903a060)
  - sv2v v0.0.13-2-g380c2b9

### S-Boxes with a latency of three cycles

There are three parameters to adapt the design.

  - LATNECY: available options are 3 and 4.
  - INVERTER_TYPE: available options are NEW_DESIGN and CANRIGHT_DESIGN.
  - STAGE_TYPE: available options are HPC1 and HPC3.

We use the notation (LATNECY, INVERTER_TYPE, STAGE_TYPE) to denote the feature of a design.

---
**(3, NEW_DESIGN, HPC3)** 

This design corresponds to the All-HPC3.1 design in Table 2 in <a href="#ref1">[1]</a>.

```bash
make syn_masked_aes_sbox_fwd NUM_SHARES=2
make syn_masked_aes_sbox_fwd NUM_SHARES=3
make syn_masked_aes_sbox_fwd NUM_SHARES=4
make syn_masked_aes_sbox_fwd NUM_SHARES=5
python get_stats.py syn/syn_masked_aes_sbox_fwd in_random
```

Running the above commands will produce the S-Box area results for security orders ranging from 1 to 4.
The first column shows the number of required random bits.
The second column reports the S-Box area excluding the area of the RNG, while the third column includes it.

| #random | area.wo (GE) | area.w (GE) |
|---------|--------------|-------------|
|  32     | 1863.3       | 3124.1      |
|  96     | 4174.7       | 7957.1      |
| 192     | 7322.7       | 14887.5     |
| 320     | 11394.7      | 24002.7     |

---
**(3, NEW_DESIGN, HPC1)**

This design might replace some HPC3.1 with HPC1 in the 3-cycle latency design, which is not shown in the paper.
<!-- However, I am curious that why it has more randomness consumption. -->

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

---
### S-Boxes with a latency of four cycles

**(4, CANRIGHT_DESIGN, HPC1)**

This design corresponds to the Canright HPC1-middle HPC1-back design in Table 2 in <a href="#ref1">[1]</a>.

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

---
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

---
**(4, NEW_DESIGN, HPC1)**

This design corresponds to the new $F_2^8$ Inverter Mixed HPC1 and HPC3.1 design in Table 2 in <a href="#ref1">[1]</a>.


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

## Reference
1. <p><a name = "ref1"></a>Efficient and composable masked aes s-box designs using optimized inverters.https://tches.iacr.org/index.php/TCHES/article/view/11942</p>
