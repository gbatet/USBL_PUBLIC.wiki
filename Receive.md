## RX topology
Receivers are arranged in the following topology.
- Square (0,1,2,3) of 6.72 cm in edge
- Distance between odd/Even pairs (1,3) and (0,2) of 9.5cm 
- Height of the square to 4 of 4.8 cm
```
     |

     0

1    4    3

     2

```
## Reference signal

The reference signal must be:
- 1024 samples long
- 250 kS/s 
- 16 bit signed
- little-endian
- Binary file (.bin)

The script to generate the signal can be found at:

[Gen signal script](https://github.com/gbatet/USBL_PUBLIC/blob/main/USBL/RX/gen.py)

A 69khz tone already made for USBL to USBL:

[USBL Reference signal](https://github.com/gbatet/USBL_PUBLIC/blob/main/USBL/RX/1024s69kHz.bin)

And a 67700 to 68300 chirp to detect a BTAG:

[BTAG Reference signal](https://github.com/gbatet/USBL_PUBLIC/blob/main/USBL/RX/4ms_68khz.bin)

## RX Script 

Here two types of scripts can be found, always with a reference signal to trigger the reception:

```
/usr/local/bin/sdmsh
```

- The reception of just a few samples after correlation for all the channels is acquired

- The delay in acquiring a full pulse can be configured after the usbl_config in sample units in the "usbl_config" instruction.

[USBL RX script](https://github.com/gbatet/USBL_PUBLIC/blob/main/USBL/RX/rx_usbl_ch.script) (Works in fishtank with USBL to USBL)

[BTAG RX script](https://github.com/gbatet/USBL_PUBLIC/blob/main/USBL/RX/rx_btag_ch.script) (Works in fishtank with BTAG to USBL)


## C Script

The script triggers the reception of the full 4-second signal and the 4 squared channels.

The following is a generical for **rx_ch.script**, must be adapted for the signal in this script

If the rx_script name is not changed the code does not need to be recompiled each time a change in the _"*.script"_ file

[C script](https://github.com/gbatet/USBL_PUBLIC/blob/main/USBL/RX/recv_ch.c)

And the already precompiled file:

[Compiled C script](https://github.com/gbatet/USBL_PUBLIC/blob/main/USBL/RX/recv_ch)
