E2E tests are configured to run with [Cypress](https://docs.cypress.io/guides/overview/why-cypress). The tests are running with WSL2 with [MobaXterm for XServer](https://mobaxterm.mobatek.net/download-home-edition.html)

## Setup WSL and Cypress

Install the prerequisite packages in WSL2
```
sudo apt update
sudo apt install libgtk2.0-0 libgtk-3-0 libgbm-dev libnotify-dev libgconf-2-4 libnss3 libxss1 libasound2 libxtst6 xauth xvfb
```

XServer 
Install [MobaXterm](https://mobaxterm.mobatek.net/download-home-edition.html) and start it. It starts also an XServer. 

Set the `DISPLAY` in `.bashrc`
```
# set DISPLAY variable to the IP automatically assigned to WSL2
export DISPLAY=$(cat /etc/resolv.conf | grep nameserver | awk '{print $2; exit;}'):0.0
```

Test the `DISPLAY`
```
echo $DISPLAY
# something like 192.168.64.1:0.0
```

Edit `.bashrc` and add the line
```
sudo /etc/init.d/dbus start &> /dev/null
```

Grant root access to `dbus` without password, but first set your favorite editor.
```
sudo update-alternatives --config editor
sudo visudo -f /etc/sudoers.d/dbus
```

In the editor add the line
```
<your_username> ALL = (root) NOPASSWD: /etc/init.d/dbus
```

Configure the Inbound Rules in the Windows Defender Firewall and allow all the connections for MobaXTerm

### Open Cypress
If everything is configured open Cypress by running 
```
./node_modules/.bin/cypress open
```
### Run the tests
Open Cypress and Listen for connections/tests. (see above) 

Run the tests
```
npx cypress run
```

Run the test and record 
```
npx cypress run --record --key 7d65b93d-1ff0-492a-99ef-db8532dc2935
```

## References
- [Introducing Cypress](https://testing-angular.com/end-to-end-testing/#introducing-cypress)
- [How to run Cypress on WSL2](https://shouv.medium.com/how-to-run-cypress-on-wsl2-989b83795fb6)
- [W3cubDocs](https://docs.w3cub.com/cypress/)
- [Cypress basics: check if element exists](https://filiphric.com/cypress-basics-check-if-element-exists)
- [Edit Sudoers / Select Editor](https://www.digitalocean.com/community/tutorials/how-to-edit-the-sudoers-file)
- [MobaXterm for XServer](https://mobaxterm.mobatek.net/download-home-edition.html)