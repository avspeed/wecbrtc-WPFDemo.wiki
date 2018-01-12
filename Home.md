The AppRTC WPF is similar to the one created by the the WebRTC project, but is a wpf desktop application built using the iConfRTC SDK.

Using the application

1- Configure the signaling server.
The signaling server is a server side process that allows for users to exchange metadata to coordinate communication.
We provide a nodejs based signaling server for testing purposes(https://github.com/avspeed/RTCSignaling.io). The ip of the signaling server is located in the App.config of the AppRTCWPF application