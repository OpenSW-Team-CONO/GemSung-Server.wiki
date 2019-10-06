## Generate video

받아들인 이미지를 기반으로 영상을 제작하는 기능
___________

### Request 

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

- videoKey : `Firebase-Realtime-Database`에 저장한 영상 제작 요청 데이터가 `Push` 되면서 생성된 키 값
- src : `Firebase-Storage`에 업로드한 이미지들의 다운로드 `url` 과 영상제작시 해당 이미지에 같이 표출할 자막으로 이루어진 배열

### Response 

영상을 제작하기 위해 많은 시간이 소요되므로 응답만 먼저 하고 영상은 제작 완료 후 클라우드에 업로드 됨
____________

- Body

```
{
    "success": true,
    "message": "Pending generate video."
}
```