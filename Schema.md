```
story {
    _id: ObjectId(),
    title: String,
    author: String,
    url: String,
    header_photo_url: String,
    published_date: Date(),
    blurb: String,
    tags: [String],
    location: GeoJSON(),
    location_name: String    
}
```