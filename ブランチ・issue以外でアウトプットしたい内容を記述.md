## Nuxt.jsのライフサイクル

![](https://user-images.githubusercontent.com/60529151/104982038-22566100-5a4d-11eb-8c8d-e8d0f95bfdbc.png)

1. ユーザーからのアクセス（Request）

2. nuxtServerInit
- Vuexストアのルートストアに定義されているときに実行されるアクション。
- Vuexの初期化したり必要データ（認証情報など）を入れたりできる。

3. middlewareやmoduleを呼び出す
- middleware：nuxtのカスタム関数
- module：機能拡張（axiosなど)

4. ページコンポーネントのvalidate関数を呼び出す
- ここでページのバリテーションが行われる。
- バリテーションが通らないとページエラーとなる。

5. asyncData()とfetch()
- コンポーネント内のローカルステートがない部分に適用される。

6. コンポーネントの読み込み（Render）
- ここからVueのライフサイクルが始まる。