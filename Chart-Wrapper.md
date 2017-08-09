## Wrapper for charts 
Include the bit below to add in charts to your open data page.  Add in sources below the dummy data source (necessary to bypass Cedar).  

```javascript
{
  "specification": {
    "inputs": [],
    "template": {
      {
        "data": [
          {
            "name": "dummy",
            "url": "http://example.org",
            "format": {
              "type": "json",
              "property": "features"
            }
          }
        ]
      {
    }
  },
  "datasets": [
    {
      "data": {
        "features": []
      }
    }
  ],
  "series": [
    {
      "category": {},
      "value": {}
    }
  ]
}
```