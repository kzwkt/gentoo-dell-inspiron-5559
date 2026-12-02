Efi exec kernel for dell 5559

fix CONFIG_CMDLINE="root=PARTUUID=b99cf646-1a2f-406a-9249-182478fb11cf rw quiet"

skip bluetooth, ethernet and weak amd display

sudo apt install gdisk 

sgdisk --partition-guid=1:b99cf646-1a2f-406a-9249-182478fb11cf /dev/sda
