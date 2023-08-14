# Kubernetes Power Monitoring

This is the companion repo to my article about determining the carbon footprint of Kubernetes pods using ESPHome smart switches and Project Kepler.

These instructions explain how to export Prometheus-compatible metrics from a Sonoff S31 wifi-enable smart switch (https://www.amazon.com/dp/B08TNF4835), flashed with ESPHome using a USB to UART adapter (https://www.amazon.com/dp/B07V556Q82), scrape them into Prometheus, and dashboard them in Grafana.
The purpose of this is to see the impact on node energy consumption, of running an isolated workload in a controlled environment.

## Sonoff S31 Smart Switch

First of all, flash the Sonoff switch with ESPHome firmware, as described in this blog - https://alfter.us/2021/12/12/using-the-sonoff-s31-with-esphome-first-time-flash/.

I tried and failed a couple of times with different USB-to-serial adapters that I had lying around; but ultimately, the one described in the blog (and for which the Amazon link is given above) worked on the first attempt. Using that adapter, the initial re-flashing of the Sonoff worked first try. After the first instance of ESPHome is running on the switch and the switch is connected to your WiFi network, you can recompile the code in your local Docker container instance (described in the blog post) and perform subsequent reflashes over-the-air.

Edit the blog's code example to add an update_interval of 1 second and supply a unique sensor name for each of your Sonoff switches - this will enable Prometheus to identify the metrics coming from each switch as belonging to their own series.

![esphome-code](https://github.com/datadoc24/kubernetes-power-monitoring/assets/22282414/b374959b-7dcf-49c4-b5f7-0cc5a7dd170d)

The 'success criterion' for this section is that you can connect to the ESPHome web UI running on the Sonoff switch itself and see the power updates refreshing in the log window every second:

![sonoff-webui](https://github.com/datadoc24/kubernetes-power-monitoring/assets/22282414/5db7e15c-e677-44a5-ad9c-12e8bb8c579e)

## Kubernetes cluster

In the unlikely event that you're reading these instructions but have no Kubernetes cluster to play with, you can set up a suitable cluster on a single Ubuntu host using the microk8s snap that ships with Ubuntu 22 Jammy Jellyfish. You also need to be able to run kubectl commands against that cluster, direct from the same PC on which you run your web browser. That's because we'll use kubectl port forwarding to allow your browser to access the web UIs of the Prometheus and Grafana services running on the cluster. Of course, if you run Ubuntu on your desktop, you can just run microk8s on that to simplify matters although you'll still need to use kubectl port forwarding to access Prometheus and Grafana because they run inside the clusterIP network.

* On an Ubuntu host, run `sudo snap install microk8s && sudo microk8s start`
* Check the install with `sudo microk8s kubectl get nodes` and/or `sudo microk8s kubectl get po -A`
* Install an up-to-date version of kubectl on your PC and put it on your path. At the time of writing, microk8s installs Kubernetes 1.27, so the kubectl version should be within one minor version of that, either way. https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/
* From your Ubuntu host, collect the 

## Collect the Sonoff's power readings and convert them 
