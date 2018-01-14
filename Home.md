The AppRTC WPF is similar to the one created by the the WebRTC project, but is a wpf desktop application built using the iConfRTC SDK.

Using the application

1- Configure the signaling server.
The signaling server is a server side process that allows for users to exchange metadata to coordinate communication.
We provide a nodejs based signaling server for testing purposes(https://github.com/avspeed/RTCSignaling.io). The ip of the signaling server is located in the App.config of the AppRTCWPF application

<img class="embeddedObject" src="https://content.screencast.com/users/AVSPEEDInc.Suppo/folders/Snagit/media/13190347-d561-4f2d-b3af-49df652fe9c8/01.11.2018-21.45.png" width="690" height="390" border="0" />

2- Run the application
The application opens up, initializes the WebRTC Engine shows the main screen that has a meeting ID field and a name field.

<!-- copy and paste. Modify height and width if desired. --> <a href="https://content.screencast.com/users/AVSPEEDInc.Suppo/folders/Snagit/media/96b24e5e-df25-41cb-ae64-42aada564fd6/01.14.2018-09.41.png"><img class="embeddedObject" src="https://content.screencast.com/users/AVSPEEDInc.Suppo/folders/Snagit/media/96b24e5e-df25-41cb-ae64-42aada564fd6/01.14.2018-09.41.png" width="600" height="480" border="0" /></a>

Enter a meeting ID and your name and press <Join Meeting> and you will join the meeting ( in the screenshot we are entering a meeting called "meeting 2"

Once you have successfully joined the meeting, you will see a preview of your own video

When another user joins the same meeting, you will both see and hear each other

<!-- copy and paste. Modify height and width if desired. --> <a href="https://content.screencast.com/users/AVSPEEDInc.Suppo/folders/Default/media/34d75848-6afe-4dba-a280-ef465faa6fad/wpfquickdemo.gif"><img class="embeddedObject" src="https://content.screencast.com/users/AVSPEEDInc.Suppo/folders/Default/media/34d75848-6afe-4dba-a280-ef465faa6fad/wpfquickdemo.gif" width="600" height="338" border="0" /></a>