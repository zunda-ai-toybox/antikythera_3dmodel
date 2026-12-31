# アンティキティラ島の機械 3Dモデル

紀元前2世紀ごろのギリシャの天文計算機「アンティキティラ島の機械」（Antikythera Mechanism）の復元を、ブラウザの中で動かせる3Dモデルです。クランクを回すと、69枚の歯車を組み合わせたしくみが動き、太陽・月・5つの惑星の位置、月の満ち欠け、暦、日食と月食の周期を示します。

<!-- 公開ページのURLが決まったら、ここに書く -->
[解説動画](https://www.youtube.com/watch?v=onhJGiUQwGA)
[ショート動画](https://www.youtube.com/shorts/kOrudSDdAyQ)

## できること

- **回す**：ドラッグで向きを、ホイールかピンチで大きさを変えます。「裏返す」で背面が見えます。
- **時間を動かす**：右側面のクランクをドラッグすると、手で回せます。速さの変更、一時停止、逆回しもできます。
- **中を見る**：「中を透かす」「分解」「歯車の系統」で、歯車のつながりが見えます。
- **現存部分を見分ける**：「現存部分」で、実際に残っている30枚の歯車に色がつきます。

くわしい操作と、針・目盛・らせんの意味は、ページの「取扱説明書を開く」から読めます。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 3Dモデル |
| `manual.html` | 取扱説明書（3Dモデルのページから開きます） |
| `THIRD_PARTY_NOTICES.md` | 使ったソフトウェアと論文の、著作権とライセンスの表示 |

3Dの表示には [three.js](https://threejs.org/) を使い、ページを開いたときにネットワークから読み込みます。ダウンロードして手元で `index.html` を開いても動きますが、インターネット接続が必要です。

## 復元について

研究にもとづく復元で、仮説と独自の解釈を含みます。

- 現存する歯車は30枚です。残りの39枚は、文字盤や碑文から推定したもの（7枚）と、Freeth ほか（2021）の復元案（32枚）です。
- 前面の惑星・太陽・竜の針の仕掛けは、復元案か仮説です。
- 出典に数値がなく、このモデルで決めた寸法もあります。くわしくは取扱説明書の「復元と仮説について」をご覧ください。

## 出典

全体の構成、歯数、寸法は、主に次の論文によります。

- Freeth, T., Higgon, D., Dacanalis, A., MacDonald, L., Georgakopoulou, M., & Wojcik, A. (2021). A Model of the Cosmos in the ancient Greek Antikythera Mechanism. *Scientific Reports*, 11, 5821. https://doi.org/10.1038/s41598-021-84310-w （[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)。論文と補足資料の数値と図をもとに、3Dモデルを新しく作りました）

ほかに参考にした主な文献：

- Freeth, T., et al. (2006). Decoding the ancient Greek astronomical calculator known as the Antikythera Mechanism. *Nature*, 444, 587–591. https://doi.org/10.1038/nature05357
- Freeth, T., Jones, A., Steele, J. M., & Bitsakis, Y. (2008). Calendars with Olympiad display and eclipse prediction on the Antikythera Mechanism. *Nature*, 454, 614–617. https://doi.org/10.1038/nature07130
- Anastasiou, M., Seiradakis, J. H., Carman, C. C., & Efstathiou, K. (2014). The Antikythera Mechanism: The Construction of the Metonic Pointer and the Back Plate Spirals. *Journal for the History of Astronomy*, 45(4), 418–441. https://doi.org/10.1177/0021828614537185
- Carman, C. C., & Di Cocco, M. (2016). The Moon Phase Anomaly in the Antikythera Mechanism. *ISAW Papers*, 11. http://dlib.nyu.edu/awdl/isaw/isaw-papers/11/
- The Inscriptions of the Antikythera Mechanism 1, 3–5. (2016). *Almagest*, 7(1). https://doi.org/10.1484/j.almagest.5.110732 ほか
- NASA JPL, Approximate Positions of the Planets. https://ssd.jpl.nasa.gov/planets/approx_pos.html （惑星の位置）
