## this part is obsolete .. todo > update or remove

## (Optional) Generate SSH key

Generate a key

`ssh-keygen -t rsa -b 4096 -C"my_email@address.com"`

Show public part of the key

`cat ~/.ssh/id_rsa.pub`

Visit the following menu at github 

`Settings | SSH Keys | Add new key `

Copy the result of the cat command under SSH key

## Clone repository

Initialise git in working map

`git init`

Clone repository

`git clone git@github.com:waternet/WaternetNautonomous.git`

Change to path and initiate and update the submodules

`cd WaternetNautonomous`

`git submodule update --init --recursive`

