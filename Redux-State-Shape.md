```
store = {
 events: {
    Events: { //This array will have multiple objects
      Group: {
         city,
         id,
         name,
         organizerId,
         private,
         state
      },
      Images: [
         eventId,
         id,
         url
      ],
      capacity,
      description,
      endDate,
      groupId,
      id,
      name,
      numAttending,
      previewImage,
      price,
      startDate,
      type,
      VenueId
  }
 },
 groups: {
    entries: [{ //This array will have multiple objects
       Images: [
          groupId,
          id,
          url
       ],
       about,
       city,
       id,
       name,
       numMembers,
       organizerId,
       private,
       state,
       type
    }]
 },
 session: {
    user: {
      email,
      id,
      username
    }
  }
}
```