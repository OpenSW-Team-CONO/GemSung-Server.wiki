## Generate video

- Endpoint 

> `[SERVER_ADDRESS]/generate`

- Method

> `POST`

- Body

```
{
	"videoKey": "testKey",
	"src": [
    {
      "path" :"https://firebasestorage.googleapis.com/v0/b/the-gemsung.appspot.com/o/testfolder%2F1.png?alt=media&token=a8a7cb60-8c5f-459d-a84f-df88dfd7e47f",
      "caption": "ninon"
    },
    {
      "path" :"https://firebasestorage.googleapis.com/v0/b/the-gemsung.appspot.com/o/testfolder%2F2.png?alt=media&token=0235b232-c12c-48d6-afb3-d4c3f12bb976",
      "caption": "negev"
    },
    {
      "path" :"https://firebasestorage.googleapis.com/v0/b/the-gemsung.appspot.com/o/testfolder%2F3.png?alt=media&token=7f9fb71d-6abb-4712-ac8a-1559c106af81",
      "caption": "hestia"
    }
		]
}
```