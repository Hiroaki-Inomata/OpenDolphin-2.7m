## OpenDolphin-2.7m

### 概要
OpenDolphin-2.7m (2.7m) は、 dolphin-dev/OpenDolphin のオープンソース電子カルテ OpenDolphin2.7.0b (2.7) の modified version（ bugfix + α）です。
 * クライアント外観・データ構造は 2.7 と完全に同一です。
 * ファイルバックアップ機能を備えています。

### インストール方法

 * [OpenOcean/OpenDolphin をカスタマイズするために知っておいた方がよいこと](https://phazor.info/OpenOcean/?p=1)
 * [OpenOcean/OpenDolphin をカスタマイズするために知っておいた方がよいこと ２](https://phazor.info/OpenOcean/?p=217)
 * [Open Dolphin 2.7.0b を Win10 にインストールしてみた](https://phazor.info/air/?page_id=543)
 * [Open Dolphin 2.7(m) を Mac OSX にインストールする](https://allnightnihon2b.net/blog-jp/?page_id=367)

　などを参考にしてください。

### クライアント起動方法
　windows か Mac であれば、ダブルクリック一発で起動します。  
  
![opendolphin on JakartaEE, Java17](https://user-images.githubusercontent.com/8698703/200154977-39c4a66a-058d-40a5-b12d-d3bc1dc7aad2.png)
  
  
### 派生プロジェクト
[OpenOcean](https://github.com/air-h-128k-il/OpenOcean)が実質的な後継プロジェクトです。  
  
* 当プロジェクト fork 後、コードメンテナンスおよびいくつかの機能が追加されています。  
* さらに将来的に DICOMviewer/PACS [HorliX](https://github.com/air-h-128k-il/HorliX) との連携も期待できます。  
  
[OpenOcean](https://phazor.info/OpenOcean/) の利用も検討してみてください。  
と言っていたのですが OpenOcean 大幅書き直しの予定（→ [DolphORCA](https://p-horlix.net/blog/?page_id=346) プロジェクトを経て [OceanMini](https://phazor.info/OpenOcean/?page_id=592) に統合されました）なのでこちらを現役復帰させる（かも）。  
現在でも使えることは使えると思います。  
ただし、安全性に関するガイドラインの Ver5.2 以降、システム停止時には本系統とは「別に」見読性確保のためのビューアを設置することが推奨されています。 
   
![OpenDolphin HTML/PDF Viewer](https://i0.wp.com/p-horlix.net/blog/wp-content/uploads/2022/05/OpenDolphin_HTML_PDF_Viewer_inomata_air-h-128k-il.png?w=900&ssl=1)
  
2.7m 系列では [OpenDolphin HTML/PDF Viewer](https://p-horlix.net/blog/?p=289) が用意されています。  
こちらはオープンソースでもなんでもないため、本リポジトリには含まれていません。  
　　
### 著作権表記  
本家の README には、松村哲理・増田茂などの名前が上がっているのですが、疑問に思うところ（PR や merge の痕跡がいっさいない、[ネット上の増田茂医師の言動がとても臨床医とは思えない](https://p-horlix.net/blog/?p=811)）があって LSC に問い合わせたところ「クレジットするには及ばない」とのことでした。  
念の為、（事業譲渡された後に）メドレーにも照会しましたが、「著作権はメドレーが完全に保有している。両氏は現在は著作権は有していない。クレジットする必要はない」とかなり明快な回答をいただいています。  
だから、ここでは特に著作権者として名前は挙げません。  
ただ、混乱を避けるためソースコード上での author 表記は残してあります。  
<br>
また、LICENSE 文書の (C) 2001-2011 Kazushi Minagawa, Digital Globe という表記は  
・他の箇所の著作権表記と整合性がつかない  
・fork 時点での時間（2016）からいっておかしい  
・そもそもこの表記自体皆川和史の手による[改竄](https://researchmap.jp/blogs/blog_entries/view/143851/cf29de114fa73c109536ac188d7e0345)である  
といった理由で変更しています。  

### OpenOcean 騒動
「OpenOcean は GPL に違反している！」と物騒な主張をする人が過去にいました。  
顛末は『[OpenOcean 怪文書](https://researchmap.jp/blogs/blog_entries/view/143851/cf29de114fa73c109536ac188d7e0345)』・『[小林慎治氏の OpenOcean に関する事実誤認](https://phazor.jp/blog/?p=336)』などにまとめてあります。  
かいつまんでいうと不適切な著作権表示を盾に「OpenDolphin-2.7 は皆川和史の個人著作だ。皆川をクレジットしていないプロダクトは全て GPL 違反だ」という主張です。  
OpenDolphin は e-dolphin 時代よりいわゆる職務著作として開発が継続されており、基本設計も e-dolphin 時代になされています。2.7 系は、e-dolphin 時代の基本設計の上に LSC がモダンなクライアント・サーバシステムに仕立て上げたという特徴があり、上記の主張はとても受け入れ難いものです。

### 佐渡秀治氏の悪意ある X ポスト
「オープンソースの世界的な専門家」を自認している佐渡秀治という人が、「OpenOcean は著作権法違反をしている」とも取られかねない主旨のポストを X 上で行なっています。  
またかという感じですが、LICENSE の改竄の事実にはいっさい触れず、LSC の著作性は無視、のいつものパターンです。  
反論などを『[オープンソース評論家？佐渡秀治氏の著作権法理解について](https://phazor.jp/blog/?page_id=769)』にまとめてあります。
  
### その他
Java17 移行が若干難しいかもしれません。  
これは、Java に加わった新機能「モジュール」に古いドルフィンのソースコードが対応していないためです。解決方法はいくつかあり、もっとも自然な方法は、邪魔になっている箇所を削除して同様の機能を実装することです。2.7m 系列では、既にこの作業を完了しています。ソースコードは要望があれば、公開しますが、まあないでしょうね。必要な方は応相談。  
JakartaEE 10 への移行作業はこれに比べると単純ですが、修正する箇所はけっこうあると思います。
    
[猪股弘明](https://phazor.info/blog-ja/?page_id=2)  
[フェイザー合同会社](https://phazor.info)（PHAZOR, LLC）  
精神科医  
