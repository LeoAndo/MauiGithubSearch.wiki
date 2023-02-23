アプリのアーキテクチャは以下のガイドラインを意識しています。<br>
https://developer.android.com/topic/architecture<br>

<img width="536" alt="スクリーンショット 2023-02-15 14 28 44" src="https://user-images.githubusercontent.com/16476224/218940816-4c492ccf-ea86-4afb-b284-2c8917a3cea6.png">

UI Layerは[UI](https://github.com/LeoAndo/MauiGithubSearch/tree/develop/MauiGithubSearch/UI) 、 Domain Layerは[Domain](https://github.com/LeoAndo/MauiGithubSearch/tree/develop/MauiGithubSearch/Domain) 、 Data Layerは[Data](https://github.com/LeoAndo/MauiGithubSearch/tree/develop/MauiGithubSearch/Data)に配置しています<br>

<img width="538" alt="スクリーンショット 2023-02-15 14 39 19" src="https://user-images.githubusercontent.com/16476224/218942319-2e769057-c501-4dd0-9243-8e45976fe76d.png">

上記のState holdersは[ViewModel](https://github.com/LeoAndo/MauiGithubSearch/blob/develop/MauiGithubSearch/UI/Detail/DetailViewModel.cs)を使う運用にしています。<br>
UI elementsは、[ContentPage](https://github.com/LeoAndo/MauiGithubSearch/blob/develop/MauiGithubSearch/UI/Detail/DetailScreen.xaml.cs)になります。<br>

## 実装メモ
- 各環境への切り替えはまだ未実装です.... [issue](https://github.com/LeoAndo/MauiGithubSearch/issues/5)
- API KEYなどの秘匿情報の管理は、はまだ未実装です.... [issue](https://github.com/LeoAndo/MauiGithubSearch/issues/5)
- ui layer
  - シンプルなロジックであれば`ViewModel`で直接Repositoryを呼び出します。
  - エラーハンドリング(try catch)は`ViewModel`で行います。
  - [Threading](https://developer.android.com/jetpack/guide/ui-layer#threading-concurrency)
  - ViewModelはStateHolderに該当します。
  - ほとんどのView Logicは「Xaml & DataBinding」で制御します
  - NavigationはShellを使います

- domain layer
  - Mauiフレームワークに依存しない、Pure C#のコードで実装する
  - [Threading](https://developer.android.com/jetpack/guide/domain-layer#threading)
  - Model(record)はこのレイヤで持つ.
  - ViewModelで同じロジックを作成したり、複数のRepositoryを呼び出してViewModelの処理が肥大化する場合はXXXUseCaseクラスを作成し処理を切り分ける運用にする。
    - https://www.youtube.com/watch?v=gIhjCh3U88I

- data layer
  - 小規模アプリでは、`domain entity` と `mapper`は不要かもしれない。`data entity`を直接UIレイヤーで使う。
    - https://www.youtube.com/watch?t=79&v=cfak1jDKM_4&feature=youtu.be
  - 異常系は、カスタムExceptionをthrowさせる。
  - [Threading](https://developer.android.com/jetpack/guide/data-layer#threading)

- Proguard / R8 (For Android)
  - Stableのライブラリを使わないと、本番リリース時に思わぬトラブルを招くので、alpha版のライブラリは極力使わない。
  - Native Androidアプリの開発にて、Navigationライブラリのalpha版利用時に痛い思いをした。https://github.com/LeoAndo/AndroidAppTemplate/issues/40#issue-925121453


# 利用パッケージ
パッケージの利用は最小限にしたい<br>
https://github.com/CommunityToolkit/Maui<br>