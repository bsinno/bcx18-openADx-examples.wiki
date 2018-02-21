Contact the Hack Coaches at the Bosch tables or via [Slack](https://github.com/bsinno/bcx18-openADx-examples/wiki/Slack-Workspace) if you want a VM in Azure.

The Azure VMs supports the same simulations as described [here](https://github.com/bsinno/bcx18-openADx-examples/wiki/AD-Rover-Simulation). However, no visualizations with Gazebo or RViz are possible. As an alternative, gzweb can be used to visualize simulations in your browser.

## Starting gzweb

After launching a simulation as described [here](https://github.com/bsinno/bcx18-openADx-examples/wiki/AD-Rover-Simulation) (use the "headless" variant), start a new terminal by pressing `Control-b` followed by `%`.

Then type the following:
```bash
$ cd ~/gzweb
$ npm start
```
After a moment, the web server will be running. You can then connect your browser to the address http://ros-N.eastus.cloudapp.azure.com:8080 where `N` is the VM ID given to you by the hack coaches.

