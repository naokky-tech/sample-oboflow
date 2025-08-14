# OBO (On-Behalf-Of) フロー サンプル

## 1. 構成の説明

このプロジェクトは **Microsoft Entra ID (旧 Azure AD)** の **On-Behalf-Of (OBO) フロー**を Python + Flask で実装したサンプルです。  
ユーザーがフロントエンドにサインインし、バックエンド API を経由して Microsoft Graph API を呼び出します。

[ブラウザ] → frontend_app → backend_app → Microsoft Graph

- **frontend_app（Flask）**
  - 認可コードフローでユーザーをサインイン
  - 中間層スコープ `api://<BACKEND_CLIENT_ID>/access_as_user` のアクセストークンを取得
  - 取得したアクセストークンを中間層へ転送

- **backend_app（Flask）**
  - 受け取ったユーザーアクセストークンを `acquire_token_on_behalf_of` に渡し、Graph 用の OBO トークン（委任スコープ `User.Read`）を取得
  - `https://graph.microsoft.com/v1.0/me` を呼び出し、ユーザー情報を返却

> **補足**
> - OBO は **委任スコープ**のみ有効です（アプリケーション権限は対象外）
> - SPA から直接 OBO を実行せず、**機密クライアント（中間層であるバックエンドAPI）** が OBO を実行します

---

## 2. 事前準備（Microsoft Entra ID のアプリ登録）

フロントエンドと中間層の 2 つのアプリ登録が必要です。  

### 2.1. バックエンド API アプリを登録

1. **アプリ登録**を新規作成
2. 「**API の公開**」で Application ID URI を設定  
   例: api://<BACKEND_CLIENT_ID>
3. スコープ `access_as_user` を追加（有効化し、「ユーザー同意可」をオン）
4. **クライアントシークレット**を作成（後で `.env` に保存）
5. **Microsoft Graph** の委任権限 `User.Read` を付与（必要に応じて管理者の同意を実施）

### 2-2. フロントエンド Web アプリを登録

1. **リダイレクト URI** を追加  
例: http://localhost:5000/auth/redirect
2. 「**API のアクセス許可**」で、自社 API（中間層）に対する `access_as_user`（委任）を追加

手順・制約の詳細は OBO 解説（Microsoft Learn）と MSAL Python ドキュメント／公式サンプルを参照してください。

- [OBO 解説（Microsoft Learn）](https://learn.microsoft.com/azure/active-directory/develop/v2-oauth2-on-behalf-of-flow)
- [MSAL Python ドキュメント](https://learn.microsoft.com/azure/active-directory/develop/msal-python-overview)
- [公式サンプル（MSAL Python）](https://github.com/AzureAD/microsoft-authentication-library-for-python)

---

## 3. セットアップ手順

### 3.1 リポジトリをクローン

```bash
git clone https://github.com/naokky-tech/sample-oboflow.git
cd sample-oboflow
```

### 3.2 仮想環境を作成して有効化

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

### 3.3 依存パッケージをインストール
```
pip install -r requirements.txt
```


---

## 4. .env ファイルの設定

### 4.1 frontend_app/.env
```
TENANT_ID=<your_tenant_id_guid>

FRONTEND_CLIENT_ID=<frontend_app_client_id_guid>
FRONTEND_CLIENT_SECRET=<frontend_client_secret>
FRONTEND_REDIRECT_URI=http://localhost:5000/auth/redirect

# 中間層のスコープ（Azure AD の「API の公開」で作成した scope）
BACKEND_SCOPE=api://<BACKEND_APP_CLIENT_ID>/access_as_user

# 中間層 API の URL
API_BASE=http://localhost:5001

# Flask セッションキー（本番ではランダムな長い文字列に変更）
FLASK_SECRET=dev-secret
```

### 4.2 backend_app/.env
```
TENANT_ID=<your_tenant_id_guid>
BACKEND_CLIENT_ID=<backend_app_client_id_guid>
BACKEND_CLIENT_SECRET=<backend_client_secret>
```

---

## 5. 起動と動作確認

### 5.1 ターミナルを2つ開く

ターミナル 1：中間層（OBO API）
```
cd obo-python/backend_app
flask --app app.py run --port 5001
```

ターミナル 2：フロントエンド
```
cd obo-python/frontend_app
flask --app app.py run --port 5000
```

### 5.2 ブラウザでアクセス

http://localhost:5000

1.	Sign in をクリック → Microsoft アカウントでサインイン
2.	Call Graph via OBO をクリック
3.	/me の JSON（displayName など）が表示されれば成功 🎉

---

## 6. 補足
* .env ファイルは .gitignore に追加し、機密情報が含まれないよう注意してください
* 実運用では HTTPS、Secure Cookie、トークンキャッシュ、エラーハンドリングの強化が必要です