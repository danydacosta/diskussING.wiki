## FetchNotices

```
Function FetchNotices()
   result = Request(FetchNotices)
   array = JSON.Decode(result)

   For each element in array
      switch(element.type)
         case 'channelJoin':
            Add in notices.channelJoin array element

         case 'channelMessage':
            Add in notices.channelMessage array element

         case 'channelLeave':
            Add in notices.channelLeave array element

         case 'channelOwner':
            Add in notices.channelOwnerarray element
      End switch
   End For
End function
```