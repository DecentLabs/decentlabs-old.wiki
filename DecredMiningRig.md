## PoW Miner rig on the Decred network

### Rationale

[Decred](https://www.decred.org/) is a new cryptocurrency with relatively low hash power in its network.  It uses the [Blake algo](https://docs.decred.org/research/blake-256-hash-function/) for hashing so there are no ASIC miners out there yet; therefore there's a decent ROI to be generated using GPU miners (for the foreseeable future).  Setting up a mining rig is also a useful experience to learn about how the network operates.

### How

- Research hardware requirements
- Buy x64 hardware + high end GPU card
- Set up [gominer](https://github.com/decred/gominer)
- Configure monitoring + any tools required for continuous operation
- Install machine on a well connected network, with preferably free electricity

### Skills needed

- Mad shopping skillz to buy a decent GPU these days :)
- x64 hardware
- Linux

### References

- [Whattomine - data source on CC mining](http://whattomine.com/)
- [PoW mining documentation](https://docs.decred.org/mining/proof-of-work/)
- [PoW mining tips](https://forum.decred.org/threads/mining-tips.477/)
- [Setting up a miner on testnet](https://forum.decred.org/threads/decred-setup-on-windows-x64-and-mining-on-testnet.394/)
- [Experimental FPGA setup](https://forum.decred.org/threads/fpga-bitstreams.827/#technical-discussion.36)
- [Other FPGA thread](https://forum.decred.org/threads/bitstream-for-ztex-1-15y.1342/)
- [USB FPGA board](https://www.ztex.de/usb-fpga-1/usb-fpga-1.15y.e.html)
- [AMD Radeon 480/580 video card](http://toptwo.bid/product/?id=7835)
- [Gigawatt co-location option](https://giga-watt.com/)

### Hardware

- cheap refurb HDD, 4gb ram, rx470 or rx480 x4 (if you can find them, else rx570, >32 Compute Units), 
- 1000w gold rated PSU (this should be the one item you don't try to find bargain basement). 
- Any mobo with 4 PCIE slots (regardless of 16x, 1x, etc), TA970 and Z97. 
- 4 pcie powered risers. 
- Any CPU that matches chipset for your mobo, stock cooling fan is fine. 
- Cost is about $1200 USD, uses roughly 15kWh of electricity per day, can dual mine ETH and DCR.