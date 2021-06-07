## コマンド実行
1. ローカルコンテナ起動

    ```
    docker-compose start
    ```
2. ブラウザにてシェルにアクセス http://localhost:8000/shell/
3. 画面左にコマンド入力
4. 三角ボタン選択
5. 右に実行結果が表示される

## コマンド
Reference: https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html

### テーブル一覧表示
```
var params = {}
dynamodb.listTables(params, function(err, data) {
  if (err) console.log(err, err.stack)
  else console.log(data)
})
```

### テーブル全件表示
```
var params = {
  ExpressionAttributeNames: {
   "#AT": "AlbumTitle", 
   "#ST": "SongTitle"
  }, 
  ExpressionAttributeValues: {
   ":a": {
     S: "No One You Know"
    }
  }, 
  FilterExpression: "Artist = :a", 
  ProjectionExpression: "#ST, #AT", 
  TableName: "Music"
 };
dynamodb.scan(params, function(err, data) {
  if (err) console.log(err, err.stack);
  else console.log(data);
});
```

### テーブル削除
```
var params = {
  TableName: "Colors"
}
dynamodb.deleteTable(params, function(err, data) {
  if (err) console.log(err, err.stack);
  else console.log(data);
})
```