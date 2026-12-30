# SmartFarm

センサーとAIで植物の生育環境を自動管理する、家庭用IoTシステム（大学の卒業制作・2026年）

- **期間**：2026年3月～6月
- **人数**：3名
- **担当**：チームリーダー、データ処理、AI、ハードウェア連携
- **コード**：https://github.com/jaehyun0620/smartfarm_ai
- **画面**：https://smartfarm-ai-kappa.vercel.app （データの表示には実機サーバーの起動が必要です）

## できること

| モード | 動作 |
|---|---|
| 自動 | 温度・湿度・明るさの基準値で機器を制御 |
| AI | Random Forestの予測で機器を制御 |
| 手動 | スマートフォンの画面から機器を操作 |

制御する機器は、ファン2台、窓2枚、LED、加湿器、ヒーターの7つです。タイマーと時刻指定の予約にも対応しています。

## 工夫した点

**1. 使う人の好みを学習に反映**
手動で操作した記録を学習データとして使い、通常のデータより比重を高くしています。

**2. ルールとAIの判断を比較**
同じセンサー値に対する2つの判断を画面に並べ、AIの動きを確認できるようにしました。

**3. 学習のやり直しに対応**
誤操作などの不要な期間を学習から除外できます。モデルは学習ごとに保存し、以前のバージョンに戻せます。

**4. 通信が途切れる問題の解決**
機器の動作中にArduinoとのシリアル通信が途切れる問題がありました。原因が電源にあることを突き止め、5Vと12Vの電源を分離し、リレー制御を見直して解決しました。サーバー側にも自動再接続を実装しています。

## 構成

```
Arduino（センサー・機器）
   ↕ USBシリアル通信（JSON）
Jetson Nano（FastAPI・Random Forest）
   ↕ HTTP（ngrok）
ダッシュボード（React）
```

## 主なAPI

| メソッド | パス | 内容 |
|---|---|---|
| GET | `/api/sensor-logs` | センサー記録の取得 |
| POST | `/api/control` | 機器のON/OFF |
| POST | `/api/mode` | モードの切り替え |
| POST | `/api/train` | モデルの再学習 |
| POST | `/api/model-rollback` | 以前のモデルに戻す |
| POST | `/api/timer` | タイマーの作成 |

## 使用技術

| 分野 | 技術 |
|---|---|
| サーバー・AI | Python, FastAPI, scikit-learn, pandas |
| フロントエンド | React 18, Vite, Recharts, Tailwind CSS |
| ハードウェア | Arduino UNO R4 WiFi, Jetson Nano |

## 実行方法

コードのリポジトリをクローンし、その直下で実行します。

```bash
# サーバー（Jetson Nano）
cd server
pip install -r ../requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000

# ダッシュボード（別のターミナル）
cd dashboard
npm install
npm run dev
```

`dashboard/src/App.jsx` の `API_BASE_URL` は、サーバーのアドレスに変更してください。
