
***

## sdg-dash の セットアップ 時 Tips!

***

インストールする環境によっては、手順どおりに進まない場合があります。試してはまったケースでの回避方法について記載。

* Git のインストール
  
  npm install のコマンド実行時に [git.exe] がインストールされているディレクトリまでのパスが必要になります。環境変数のPATHに設定しておきます。



* npm install コマンドでのエラー

  コンパイルをするために VCのコンパイラ と Python 2系の実行ファイルのインストールと、npm config への登録が必要になります。
  
  Microsoft 社から [Microsoft + Node.js Guidelines](https://github.com/Microsoft/nodejs-guidelines/) が出ているので、その [Environment setup and configuration](https://github.com/Microsoft/nodejs-guidelines/blob/master/windows-environment.md) を参照しながら VC と Python 2系のインストールし、npm config へ登録する必要があります。
  
  例）
  
  > npm config set msvs_version 2015
  
  > npm config set python C:\python27\python.exe
    
  or
  
  > npm config set msvs_version 2017
  
  > npm config set python C:\Python27\ArcGISx6410.6\python.exe
  
* bower install コマンドでのエラー
  
  git プロトコルでの取得で、モジュールの取得に失敗してエラーになる場合があります。[gitプロトコルを強制的にhttpsに変更する](http://rochefort.hatenablog.com/entry/2013/03/26/000013) などを参照し対応します。
  
  例）
  
  > git config --global url."https://".insteadOf git://
    

* ember server コマンドでのエラー
  
  実行の段階で、ember server をすると、avenir-regular フォントが見つからないためにエラーが発生する場合があります。次のようなエラーが表示されるので、エラーで表示されている  「_loader.scss」 （ [sdg-dash] > [node_modules] > [calcite-bootstrap] > [dist] > [sass] > [calcite] > [_loader.scss] ）の65行目付近を修正後、再度、ember server　のコマンドを実行します。
  
  エラー：
  
  > Warning: ignoring input sourcemap for ./vendor/bootstrap-select/bootstrap-select.min.js because ENOENT: no such file or directory, open 'C:\clonedpath\sdg-dash\tmp\concat_with_maps-input_base_path-g5GYivdE.tmp\0\vendor\bootstrap-select\bootstrap-select.js.map'
File: C:/clonedpath/sdg-dash/tmp/sass_compiler-input_base_path-LunyWCGx.tmp/2/calcite/_loader.scss (65)
".loader-text" failed to @extend ".avenir-regular".
The selector ".avenir-regular" was not found.
Use "@extend .avenir-regular !optional" if the extend should be able to fail.
  
  修正：
  
  >  @extend .avenir-regular
  
  ↓   ↓   ↓
  
  >  @extend .avenir-regular !optional 