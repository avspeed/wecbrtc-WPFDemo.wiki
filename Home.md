The AppRTC WPF is similar to the one created by the the WebRTC project, but is a wpf desktop application built using the iConfRTC SDK.

Using the application

1- Configure the signaling server.
The signaling server is a server side process that allows for users to exchange metadata to coordinate communication.
We provide a nodejs based signaling server for testing purposes(https://github.com/avspeed/RTCSignaling.io). The ip of the signaling server is located in the App.config of the AppRTCWPF application

<img class="embeddedObject" src="https://content.screencast.com/users/AVSPEEDInc.Suppo/folders/Snagit/media/13190347-d561-4f2d-b3af-49df652fe9c8/01.11.2018-21.45.png" width="690" height="390" border="0" />

2- Run the application
The application opens up, initializes the WebRTC Engine shows the main screen that has a meeting ID field and a name field.

<!-- copy and paste. Modify height and width if desired. --> <a href="https://content.screencast.com/users/AVSPEEDInc.Suppo/folders/Snagit/media/2629fd82-db2d-4341-b8a7-7944264a5c4d/01.11.2018-22.27.png"><img class="embeddedObject" src="https://content.screencast.com/users/AVSPEEDInc.Suppo/folders/Snagit/media/2629fd82-db2d-4341-b8a7-7944264a5c4d/01.11.2018-22.27.png" width="540" height="333" border="0" /></a>

Enter a meeting ID and your name and press <Join Meeting> and you will join the meeting ( in the screenshot we are entering a meeting called "Meeting 1"

Once you have successfully joined the meeting, you will see a preview of your own video

<!-- copy and paste. Modify height and width if desired. --> <a href="https://content.screencast.com/users/AVSPEEDInc.Suppo/folders/Snagit/media/92589ad6-41bc-4f26-8c77-0be81f726bf9/01.12.2018-08.13.png"><img class="embeddedObject" src="https://content.screencast.com/users/AVSPEEDInc.Suppo/folders/Snagit/media/92589ad6-41bc-4f26-8c77-0be81f726bf9/01.12.2018-08.13.png" width="444" height="651" border="0" /></a>


