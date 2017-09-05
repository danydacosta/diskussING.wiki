## FetchNotices

<pre>
<b>Function</b> FetchNotices()
   result = Request(FetchNotices)
   array = JSON.Decode(result)

   <b>For each</b> element in array
      <b>switch</b>(element.type)
         <b>case</b> 'channelJoin':

            <i>Add the <a href="https://github.com/danydacosta/diskussING/wiki/Methods-function-pseudocode#addnotification">notification</a> label in hided channels</i>
            AddNotification(element.channel)
 
            <i>Write friendly message to inform concerned users</i>
            Add in connectedUser.connectedChannels.messages: new Message("Server", "element.nick joins the channel", "element.time")
            
         <b>case</b> 'channelMessage':

            <i>Add the notification label in hided channels</i>
            AddNotification(element.channel)
 
            <i>Write friendly message to inform concerned users</i>
            Add in connectedUser.connectedChannels.messages: new Message("element.nick", "element.message", "element.time")

         <b>case</b> 'channelLeave':

            <i>Add the notification label in hided channels</i>
            AddNotification(element.channel)
 
            <i>Write friendly message to inform concerned users</i>
            Add in connectedUser.connectedChannels.messages: new Message("Server", "element.nick has left the channel", "element.time")

         <b>case</b> 'channelOwner':
            
            <i>Add the notification label in hided channels</i>
            AddNotification(element.channel)
 
            <i>Write friendly message to inform concerned users</i>
            Add in connectedUser.connectedChannels.messages: new Message("Server", "Owner of the channel is now element.channel.nick", "element.time")

      <b>End switch</b>
   <b>End For each</b>
<b>End function</b>
</pre>

## AddNotification

<pre>
<b>Function</b> AddNotification(channel)
   <b>For each</b> channel in connectedUser.connectedChannels
      <b>If</b> not channel.isCurrentChannel
         notifications + 1
      <b>End if</b>
   <b>End For each</b>
<b>End function</b>
</pre>

## 
<pre>
<b>Function</b> 
   
<b>End function</b>
</pre>