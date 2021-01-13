- Claiming an OpsMan with Toolsmiths and using its BOSH Director for your BOSH experimentation
    - Install bash-it
        - If you are using MacOSX and your default terminal program is zsh, you need to change it to bash. To do so you need to run 'chsh -s 
          /bin/bash' command.
        - Check out a clone of this repo to a location of your choice, such as git clone --depth=1 https://github.com/Bash-it/bash-it.git 
          ~/.bash_it
        - Run ~/.bash_it/install.sh
    - git clone git@github.com:pivotal-cf/denver-bash-it ~/workspace/denver-bash-it
    - cd ~/workspace/denver-bash-it
    - ./install.sh <Team Name>
    - bash-it reload
    - Get Toolsmiths API token from the `Shared-PCF Metrics/toolsmiths-api-token` shared LastPass folder
    - Use `smith` CLI with that token to list environments and claim one
    - Take the `.json` file of your newly claimed environment and place it in a `claimed` folder __somewhere__ inside `denver-locks` (doesn't 
      much matter where; it just needs to follow this convention). Don't commit it though
    - Run `pcf-target YOUR-ENV` where `YOUR-ENV` is the environment you just claimed
    - Tada, now we should have a BOSH via this newly claimed TAS environment. Let's do some stuff
