## GET /api/article で記事一覧が取得できない

### 原因

EC2インスタンスの容量不足

### 対応

以下のコマンドを実行

```shell
sudo journalctl --vacuum-time=3days
```

journalディレクトリには、システムのログなどが記録されている。
上記のコマンドで直近3日分のログだけ残して、それより古いものは削除する。

### 参考

- https://qiita.com/H-Iida/items/ddb3c7e22edc806238ea

### 備考

GET /api/article だけが実行できなかった理由は不明