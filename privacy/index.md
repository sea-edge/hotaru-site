---
title: プライバシーポリシー / Privacy Policy
lang: ja
---

# Hotaru プライバシーポリシー

最終更新日：2026年12月2日

[English](#hotaru-privacy-policy)

Hotaru（以下「本アプリ」）は、sea-edge（以下「開発者」）が提供する、端末の中で AI を動かすアプリです。このページでは、Google Play 版 0.1.3 の動作を含め、本アプリでどのような情報が端末の外に送られるかを説明します。

## 1. 基本方針

- 通常のチャット、文書への質問、画像生成は端末内で処理します。Web 検索や報告など、選んだ機能に応じて外部に送られる内容は下記のとおりです。
- アカウント登録は不要です。
- 広告は表示せず、広告のためのツール（SDK）も組み込んでいません。利用状況を分析するためのツールは、2.1 の ML Kit を除いて組み込んでいません。

## 2. 外部サービスや他のアプリに渡す情報

### 2.1 Gemini Nano の対応状況を確認するとき・利用するとき

Hotaru は初回案内やモデル画面などで Google の ML Kit を使い、Gemini Nano の利用可否を確認します。対応端末では Google のシステムサービス AICore を使って推論します。ML Kit は診断、利用状況の分析、API の改善や不正利用の検出のため、次の情報を Google に送ります。

- 端末の情報（メーカー、機種、OS のバージョン、利用可能な機械学習アクセラレータ）
- 本アプリの情報（パッケージ名、バージョン）
- ユーザー・端末などの識別子、インストールごとの識別子
- 入力と出力のサイズ、処理時間などの性能指標、機能の設定・バージョン、設定言語、イベントの種類、エラーコード

入力した文章・画像や回答の内容は端末内で処理されます。診断情報の詳細は Google の資料をご覧ください。[ML Kit のデータ開示](https://developers.google.com/ml-kit/android-data-disclosure)・[Google のプライバシーポリシー](https://policies.google.com/privacy)

### 2.2 Web 検索をオンにしたとき

送信時に「Web 検索」がオンなら、そのメッセージの本文を検索語として Brave Search または DuckDuckGo に送ります。既定はオフです。設定でオンの状態を次のメッセージにも引き継げます。自動設定では登録済みの API キーを Brave Search に送り、キーがない場合や検索が失敗した場合は DuckDuckGo を利用します。

上位の検索結果のページに接続して関連箇所を読み込みます。検索サービスと接続したサイトには、IP アドレス、Hotaru のバージョン、端末の言語などの通信情報が伝わります。出典の URL や引用を、端末内の会話履歴に保存します。

送られた情報は、各サービスのプライバシーポリシーに従って扱われます（[Brave Search](https://search.brave.com/help/privacy-policy)、[DuckDuckGo](https://duckduckgo.com/privacy)）。

### 2.3 AI モデルを検索・ダウンロードするとき

Hugging Face または Civitai で検索すると、検索語や指定したモデルの ID がそのサービスに伝わります。モデルを選んで取得すると、配布元や配信用のサーバーには、リクエストしたファイル、IP アドレスなどが伝わります。認証情報を登録している場合は、Hugging Face へは Hugging Face のトークン、Civitai へは Civitai の API キーを送ります。これらと Brave Search のキーは、Android Keystore の鍵を使って端末内に暗号化して保存します。

### 2.4 不適切な出力を報告するとき

報告を確定すると、報告 ID、対象の種類、理由、任意のコメント、モデル ID、アプリのバージョンと、次の対象内容を HTTPS で開発者へ送ります。

- チャットの回答は、その回答の本文。
- 生成画像は、画像の生成に使ったプロンプト、seed（生成時の乱数の値）、モデル名。
- 合成音声は、読み上げ用の入力文、声の種類、モデル名。

画像ファイルや音声ファイルは添付しません。報告対象のテキストやコメントに個人情報が含まれる場合は、その情報も送られます。端末には報告と送信状態が保存されます。オフラインなどで送信待ちになった報告は、接続が回復すると自動で再送を試みます。受付済みか確認できない場合は自動再送を止め、報告一覧から再試行できます。

0.1.3 では、設定の「端末内の通報」から端末の控えを個別または一括で削除できます。作成から 30 日を過ぎた控えは、次の起動、一覧表示、配信処理などの際に消去します。開発者が受信した報告の削除は、6 章の窓口で受け付けます。

報告は、開発者が管理する Google スプレッドシートに（Google Apps Script を通して）保存し、不適切な出力を減らすためのフィルターの改善にだけ使います。報告の保持期間は受信から 365 日です。

### 2.5 マイク・読み上げ・通知

音声入力を選んだときは、マイクの許可を求めます。音声は Android の端末内音声認識または対応する端末内モデルで処理します。Hotaru の音声合成モデルを導入した場合は、端末内で音声を生成します。システム読み上げを選ぶと、読み上げる本文を Android で選択中の音声エンジンに渡します。0.1.3 では、導入済みのオフライン音声を確認できないと読み上げを停止します。以前の版でエンジンが音声の情報を提供しない場合、そのエンジンによる本文の取り扱いや通信は提供元と端末の設定に従います。

通知の許可は、モデルのダウンロード、回答生成、画像生成の進行を Android に表示するために使います。ダウンロードの通知にはモデル名と進捗が表示されます。

## 3. 端末内に保存される情報

会話履歴、取り込んだ文書の本文と検索用データ、添付・録音、生成画像・音声、モデル、設定、報告の控えは本アプリ専用の領域に保存されます。会話、文書、モデルなどはそれぞれの画面から削除できます。Android の設定でアプリのストレージを消去するか、アンインストールすると、アプリ専用領域のデータが削除されます。開発者がすでに受け取った報告の削除は、6 章の窓口で受け付けます。

会話履歴の復元に対応する版は下書きや編集・再生成前の回答も端末に保存します。保存した過去の版は履歴画面から削除できます。Markdown 出力を選ぶと、会話本文、システムプロンプト、思考過程、出典などが選択した保存先に書き出されます。保存先にクラウドサービスを選ぶと、そのサービスにもコピーが保存されます。

## 4. 第三者への提供

画像を共有すると、その画像を Android の共有画面で選択したアプリへ渡します。画像や音声を端末の共有ストレージに書き出した場合は、保存先にコピーが残ります。本アプリを削除しても、共有先のコピーや、取り込み元の写真・文書は残ります。削除するには保存先や共有先の機能をご利用ください。開発者が情報を第三者に提供するのはこのポリシーに記載した場合に限り、情報を販売することはありません。

## 5. 子どもの利用

本アプリは 13 歳未満の子どもを対象としていません。

<span id="data-deletion"></span>

## 6. 削除の依頼・お問い合わせ

Hotaru の開発者 sea-edge が受信した報告の削除を依頼するには、[kaihatsu.dev@gmail.com](mailto:kaihatsu.dev@gmail.com) にご連絡ください。対象を特定できるよう、報告した日時と、分かる場合は報告 ID をお知らせください。照合した報告の本文、コメント、理由、付随する識別情報を受付記録から削除します。削除依頼がない報告の保持期間は受信から 365 日です。端末内の控えは、設定の「端末内の通報」から削除できます。このポリシーについてのお問い合わせも同じ窓口で受け付けます。

[Deletion instructions in English](#data-deletion-en)

## 7. 改定

このポリシーを変更する場合は、このページで告知します。

---

# Hotaru Privacy Policy

Last updated: December 2, 2026

Hotaru ("the app") is an app by sea-edge ("the developer") that runs AI on your device. This page explains what information leaves your device, including the behavior of version 0.1.3 on Google Play.

## 1. Our approach

- Ordinary chat, document questions and image generation run on your device. The information sent when you use features such as web search or reporting is described below.
- No account is required.
- The app shows no ads and contains no advertising SDKs. Apart from ML Kit (section 2.1), it contains no analytics SDKs.

## 2. Information sent to other services or apps

### 2.1 Checking or using Gemini Nano

Hotaru uses Google ML Kit to check whether Gemini Nano is available, including during onboarding and on the models screen. On supported devices, Google's AICore system service runs inference. ML Kit sends the following information to Google for diagnostics, usage analytics, API improvement and abuse detection.

- Device information (manufacturer, model, OS version and available machine learning accelerators)
- App information (package name, version)
- User, device or other identifiers, as well as per-installation identifiers
- Input and output sizes, performance metrics such as latency, feature configuration and version, configured languages, event types and error codes

The content of your prompts, images and answers is processed on your device. Google describes the diagnostic information in its documentation. [ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure) and [Google Privacy Policy](https://policies.google.com/privacy)

### 2.2 When you turn on web search

If web search is on when you send a message, Hotaru sends the message text as a query to Brave Search or DuckDuckGo. Web search is off by default. You can choose to keep it on for subsequent messages. In automatic mode, Hotaru sends your configured API key to Brave Search. It uses DuckDuckGo when no key is configured or the Brave search fails.

Hotaru opens top result pages to read relevant passages. Search providers and the sites contacted receive request information including your IP address, Hotaru version and device language. Source URLs and excerpts are saved in your local chat history.

That information is handled under each service's privacy policy ([Brave Search](https://search.brave.com/help/privacy-policy), [DuckDuckGo](https://duckduckgo.com/privacy)).

### 2.3 When you search for or download AI models

When you search Hugging Face or Civitai, that service receives your search terms or the model ID you entered. When you choose a model to download, the provider and its delivery servers receive the file request and information such as your IP address. If you configure credentials, Hotaru sends your Hugging Face token to Hugging Face and your Civitai API key to Civitai. Hotaru stores these credentials and any Brave Search key encrypted on your device using a key in Android Keystore.

### 2.4 When you report an output

When you confirm a report, Hotaru sends the developer a report ID, output type, reason, optional comment, model ID, app version and the following information about the selected output over HTTPS.

- For a chat answer, the text of that answer.
- For a generated image, its prompt, seed (the random value used in generation) and model name.
- For synthesized speech, the input text, voice and model name.

Image and audio files are not attached. Any personal information in the reported text or your comment is included. A copy of the report and its delivery status are stored on your device. The app automatically attempts to resend pending reports when a connection becomes available. If it cannot determine whether a report was received, it pauses automatic retries and lets you retry from the reports list.

In version 0.1.3, you can delete individual local copies or clear the list from Local reports in Settings. The app removes copies more than 30 days old during activities such as startup, opening the list or processing delivery. To delete a report the developer has received, use the contact in section 6.

The developer receives reports through Google Apps Script and stores them in a Google Sheets spreadsheet to improve content filtering. The retention period is 365 days from receipt.

### 2.5 Microphone, read-aloud and notifications

Hotaru requests microphone permission when you choose voice input. Android's on-device speech recognizer or a compatible local model processes the audio. Hotaru's downloadable speech synthesis model also runs on your device. When you choose system read-aloud, Hotaru passes the text to the speech engine selected in Android. Version 0.1.3 stops system read-aloud when it cannot verify an installed offline voice. In earlier versions, if the engine does not identify its available voices, its handling of the text and use of the network depend on the provider and your device settings.

Hotaru uses notification permission to show model downloads, answer generation and image generation in progress. Download notifications show the model name and progress.

## 3. Information stored on the device

The app's private storage holds chat history, imported document text and indexes, attachments, recordings, generated images and audio, models, settings and local report copies. You can delete conversations, documents and models from their respective screens. Clearing the app's storage in Android settings or uninstalling removes the data in its private storage. To delete a report already received by the developer, use the contact in section 6.

Versions with conversation history restoration also keep drafts and earlier answers on your device. You can delete saved versions in the history screen. When you export a conversation as Markdown, the file can contain messages, the system prompt, reasoning and sources. Selecting a cloud destination saves a copy with that provider.

## 4. Sharing with third parties

When you share an image, Hotaru passes it to the app you choose in the Android share sheet. Saving an image or audio file to shared storage creates a separate copy. Shared copies and original photos or documents you imported remain after you uninstall Hotaru. Use the destination app or storage location to delete those copies. The developer shares information only as described in this policy and does not sell it.

## 5. Children

The app is not directed at children under 13.

<span id="data-deletion-en"></span>

## 6. Deletion requests and contact

To ask sea-edge, the developer of Hotaru, to delete a report it received, email [kaihatsu.dev@gmail.com](mailto:kaihatsu.dev@gmail.com). Include the approximate time you submitted the report and its report ID if you know it. After verifying which report you mean, the developer deletes its content, comment, reason and associated identifiers from the records. Reports are otherwise retained for 365 days from receipt. To remove a local copy, open Local reports in Settings. You can also use this email address for questions about this policy.

## 7. Changes

Changes to this policy will be announced on this page.
