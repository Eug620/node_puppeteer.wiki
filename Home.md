Welcome to the node_puppeteer wiki!

### Down Image
```js
const https = require('https')
const http = require('http')
const fs = require('fs')
const imageList = ''
const FetchImages = (url, idx) => {
  return new Promise((resolve, reject) => {
    const ownPath = url.split('?')[0]
    const lists = ownPath.split('/')
    const fileName = lists[lists.length-1]
    https.get(url, res => {
      const path = `${__dirname}/downloadFile/${fileName}`
      const filePath = fs.createWriteStream(path)
      res.pipe(filePath)
      filePath.on('finish', () => {
        filePath.close()
        console.log('down success',idx, fileName);
        resolve()
      })
    }).on('error', val=>{
      console.log('error',idx, val, fileName );
      reject(val)
    })
  })
}

const GetImageList = () => {
  http.get(imageList, res => {
    const list = []
    res.on('data', val => {
      list.push(val)
    })
    res.on('end' ,async val => {
      const { result } = JSON.parse(Buffer.concat(list).toString())
      for (let index = 0; index < result.length; index++) {
        const element = result[index];
        await FetchImages(element.image_url, index)
      }
    })
  })
}
GetImageList()
```