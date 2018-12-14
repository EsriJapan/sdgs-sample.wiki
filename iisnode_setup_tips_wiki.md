
***

## Windows Server への iisnode の セットアップ

***

Node.js で作成されたAPIの運用環境として、Windows Server 2016 環境での iisnode のインストール設定と動作確認について記載。



1. iisnode の システム要件：

   * Windows Server 2016 x64
   * IIS 10.0
   * IIS URL Rewrite エクステンション
   * 最新の node.js x64 バイナリ
   * 最新の iisnode v0.22.1 x64

   ＊IIS URL Rewrite エクステンションを利用するには、IIS で次のものをインストールしておく必要があります。

       ・[Application Development] > [ASP.NET 3.5]
       ・[Apolication Development] > [ASP.NET 4.6]
       ・[Management Tools] > [IIS Management Scirpts and Tools]
    

2. iisnode の インストール：

   * IIS URL Rewrite extension：
    https://www.iis.net/downloads/microsoft/url-rewrite
    上記のページの下部にある Download URLから、Japanese x64を選択してダウンロード後、ウィザードに従ってインストールを行います。
    
   * node.js x64：
    https://nodejs.org/ja/
    上記のサイトから、最新の x64 の安定版をダウンロード後、ウィザードに従ってインストールを行います。
    
   * iisnode：
    https://github.com/tjanczuk/iisnode/releases/download/v0.2.21/iisnode-full-v0.2.21-x64.msi
    上記のgithub で、最新の full 版をダウンロード後、ウィザードに従ってインストールを行います。正常にインストールされると「C:\Program Files\iisnode」の下に、必要なものがインストールされます。

    
3. iisnode の Samples の設定と動作確認：

   * コマンドプロンプトを管理者モードで起動し、iisnode のディレクトリへ移動します。
      `>cd "C:\Program Files\iisnode"`
   
   * コマンドプロンプトで setupsamples.bat を実行します。
      `>setupsamples.bat`
    プロンプト画面に詳細のメッセージが表示されるので、内容を確認後、Return キーで次へ進みます。
   ＊ 上記の setupsamples.bat は"C:\Program Files\iisnode\www" を IISの"Default Web Site/node" として 仮想ディレクトリを作成 もしくは 更新 するバッチファイルです
   
   * Samples の動作確認をします。
   ブラウザで、http://localhost/node へアクセスします。
   上記までのインストールと Samples.bat が正常に設定されていれば、次のようなサンプル一覧が表示されますので、それぞれクリックして動作確認を行います。

     * helloworld 
     * logging
     * defaultdocument
     * configuration
     * urlrewrite
     * express

      以上まで動作確認できていれば、iisnode は問題なく設定が完了しています。

   ＊ 本番環境では最終的には、ここで設定したIISの"Default Web Site/node" は無効化しておくことを推奨します。

4. iisnode インストールの参考サイト：
  
   https://www.simplymigrate.com/2017/04/11/internet-information-server-iis-node-js-in-producton-iisnode/


***

## iisnode の 設定変更 Tips!

***

環境によっては、手順どおりに行った場合でも node.exe のプロセス起動で失敗する場合があるようで、その時には次のようなエラーメッセージが表示されます。

* エラーメッセージ

    The iisnode module is unable to start the node.exe process. Make sure the node.exe executable is available at the location specified in the system.webServer/iisnode/@nodeProcessCommandLine element of web.config. By default node.exe is expected in one of the directories listed in the PATH environment variable.

* 回避方法

    次のような手順で、IIS Manager の構成エディターから、iisnode の設定項目 nodeProcessCommandLine に node.exe へのパスを設定します。

    ```
    1) [IIS Manager] > [サーバーホスト名] > [構成エディター] をダブルクリック
    2) [セクション]  > [system.webServer/iisnode] を選択
    3) [nodeProcessCommandLine] の項目で、「node.exe」 ⇒ 「"C:\Program Files\nodejs\node.exe"」 のフルパスに変更
    4) [適用]ボタンで設定を反映
    ```

  回避方法の参考サイト：

  https://support.plesk.com/hc/en-us/articles/360004195813-Node-js-application-is-not-working-on-Plesk-for-Windows-The-iisnode-module-is-unable-to-start-the-node-exe-process
