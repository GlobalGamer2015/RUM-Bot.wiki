Original code found here: [WhatUpIan](https://whatupian.locals.com/post/2664695/how-to-add-rumble-chat-to-your-live-stream-updated-3-17-23)

With this version, you can use your Popout Stream Chat URL in browser source and it will disappear instantly after 5 seconds.

Steps to use this:
1. Open OBS.
2. Add 'Browser' source.
3. Right click on 'Browser' source and click Properties.
4. Copy and Paste the code below into Custom CSS text area.
5. Right click on 'Browser' source and click Filters.
6. Under Effect Filters, click + and choose one of the following:
- Color Key - Removes slower and has a temporary green background.
- Chroma Key - Removes quicker with no temporary green background.
7. Click on Select Color.
8. Paste "#008000" into HTML text area.

![image](https://github.com/GlobalGamer2015/RUM-Bot/assets/19220996/955754d7-fcc2-40d8-a912-a2730428b5a1)

![image](https://github.com/GlobalGamer2015/RUM-Bot/assets/19220996/b8c7c3e2-b7ba-4d45-8767-e421d2561647)

9. Click Close.
10. Right click on 'Browser' source and click Properties.
11. Paste in URL Text Area your Popout Stream Chat URL - **You will need to do this each stream**
12. In Width Text Area, type 700.
13. In Height Text Area, type 1400.
14. With the "Browser" source selected, click and drag this (image to the right) until the top (number) px says 193 px.
![image](https://github.com/GlobalGamer2015/RUM-Bot/assets/19220996/f2364330-7cad-466a-b868-742219cc2813)
15. With the "Browser" source selected again, click and drag this (image to the right) until the bottom (number) px says 183 px.
![image](https://github.com/GlobalGamer2015/RUM-Bot/assets/19220996/71511ac6-0e56-45fe-8bae-8c2eb60e06a0)

Afterwards, the red outline should look like this:
![image](https://github.com/GlobalGamer2015/RUM-Bot/assets/19220996/f9968d82-0236-4f08-b646-14534ff94830)


Code:

`body {
  background-color: green !important; /* Use a source key to remove this background color; */
  margin: 0px auto;
  overflow: hidden;
}
.container {
  background: green !important; /* Use a source key to remove this background color; */
}
.chat {
  z-index: 900;
  position: fixed;
  top: 0px;
  left: 0px;
  min-width: 700px;
  max-width: 700px;
  font-size: 28px;
}
.chat--height {
  height: 100vh;
}
#chat-history-list {
  overflow: hidden;
  align-self: flex-end;
}
.chat-history--row {
  background: rgb(2,0,36);
  background: linear-gradient(9deg, rgba(2,0,36,1) 0%, rgba(189,189,189,1) 0%, rgba(255,255,255,1) 100%);
  padding:8px;
  border-radius: 10px;
  animation: hideAnimation 0s ease-in 5s;
  animation-fill-mode: forwards;
  padding: 10px;
  text-align: center;
}
@keyframes hideAnimation {
  to {
    visibility: hidden;
    width: 0;
    height: 0;
  }
}
.chat-history--user-avatar {
  width: 60px;
  height: 60px;
  border-radius: 100;
}
.chat-history--username {
  color: #008000; /* Username Color */
  font-weight: 800;
  padding: 1px;
  overflow: hidden;
}
.chat-history--badges-wrapper .chat-history--user-badge {
  width:30px;
  height:30px;
}
.chat-history--message-wrapper .chat-history--emote {
  width:48px;
  height:48px;
}
i.user-image--letter {
  width:60px;
  height:60px;
}
.chat-history--message {
  color: #000000; /* Message Text Color */
  display: block;
  overflow: hidden;
  font-weight:600;
}
/* Below Removes Unwanted Sections */
div.chat--header {
  display: none;
}
div.chat--signin-container {
  display: none;
}
ul#chat-sticky-rants {
  display: none !important;
}
/* Rumble Rants */
#chat-sticky-rants {
  z-index:1000;
  background: #061726;
  padding:10px 0px;
  position: fixed;
  top: 0px;
  left: 700px;
  min-width: 1000px;
  max-width: 1000px;
  font-size: 28px;
}`
