# 原作の構造解析

基準は [ashoji/tale-of-yusha の main 取得時点](https://github.com/ashoji/tale-of-yusha/tree/2825908e2147ee07676ee6d88a91548c16bfdf03)（2825908e2147ee07676ee6d88a91548c16bfdf03）。以下 G は [js/game.js](../js/game.js)、D は [js/data.js](../js/data.js)。数字はこの版の1始まりの行。静的な読解と実行で確認した範囲を分けて示す。

## 導入と検証

原作は公開。GitHub の権限は pull 可、push 不可。upstream は https://github.com/ashoji/tale-of-yusha.git 。origin は tyatan240/learning-yusha の親が ashoji/tale-of-yusha であること、公開設定、両 main のSHA一致を確認して接続済み。上流へのPR誤送信を避け、PRのベースはフォーク側 main に明示する。

ルートで次を実行。ビルド不要。ブラウザで http://127.0.0.1:8000/ を開き、下→決定で新規開始。

```sh
node --test tests/data.test.js
python3 -m http.server 8000 --bind 127.0.0.1
```

- Node v24.22.3 で上記テストは1ファイル成功。node tests/data.test.js でも9スイート21件成功。tests/data.test.js:13–25 が D を new Function で読み、32–207 が敵・遭遇表・道具・装備・魔法・成長・店・地図を検証。208以降は G の文字列検査を含み、戦闘の実行保証にはならない。.github/workflows/ci.yml:3–19 は main 向けPRで Node 22 を指定。CI環境での再実行は未確認。
- ローカルHTTP経由の Chromium（390×844）で title → field、mapId=world とフレーム進行を確認。下矢印→Enter と、タッチエミュレーションで下→Aの各中央を約120ms押した場合に成功。両ボタン左上から各5pxの点ではタイトルに留まった。原因未特定。実機の端、短いタップ、横画面、音の聴取、全編クリアは未検証。favicon.ico は404、HTMLと両JSは200。
- README.md は原作説明、screenshots/ は title・field・town・battle のPNG。 .github/CODEOWNERS:1 は @ashoji を指定。 .github/pull_request_template.md はPR用。 .github/workflows/deploy.yml:3–22 は main push で Azure 用シークレットを参照する。フォーク側の公開方式・所有者設定は公開前に再検討する。今回は変更もデプロイも行わない。

## 起動、状態、描画

index.html:27–42 に 256×240 の gameCanvas と十字・A/BのDOMがあり、D → G の順で通常スクリプトを読む。D の定数は同じページの G が直接参照する。G:1904–08 の load で _game を生成。Game.constructor（343–364）は title、各カーソル、battle、shop、会話・確認・フェードのコールバック、endingPhase、chestStates を保持。init/newGame（366–382）は world (10,45)、Lv1、HP15、20G、薬草3個、装備なし、訪問済み startTown から開始する。G:1912–2157 の DEBUG は場面移動・戦闘・所持品変更等の手動確認用。

```mermaid
flowchart LR
  Load[load] --> Start[Game.start]
  Start --> Frame[frame 加算]
  Frame --> Update[updateFade と状態別 update]
  Update --> Render[状態別 render とフェード]
  Render --> Clear[clearJP]
  Clear --> RAF[requestAnimationFrame]
  RAF --> Frame
```

G:384–402,1845–1901。更新・描画はフレーム単位。フェードは独立し、field は fadeDir がある間入力を返す。会話終了は field に戻してから msgCb を呼ぶ（1485–1503）。図は主要経路。選択中の小画面 menuSub と戦闘内 phase は別階層。

```mermaid
stateDiagram-v2
  [*] --> title
  title --> field: 新規または読込成功
  title --> dialog: 読込失敗
  field --> menu: B
  menu --> field: 閉じる
  menu --> confirm: タイトルへ
  confirm --> title: 承諾
  confirm --> menu: 取消
  menu --> warpSelect: 移動魔法
  warpSelect --> field
  field --> dialog: 会話または宝箱
  menu --> dialog: 保存や道具
  dialog --> menu: コールバック
  field --> shop
  shop --> dialog: 購入処理
  dialog --> shop: 店に復帰
  shop --> field
  field --> inn
  inn --> dialog
  inn --> field
  dialog --> field
  field --> battle
  battle --> field: 勝利または逃走成功または復活
  battle --> ending: ゾムト撃破
  ending --> title
```

注意点として読込失敗時にも dialog 終了先が field になる。初回 player=null のまま進むケースは回帰試験候補（G:347,559–575,1493–1503,1828–1843）。実障害の再現は未確認。

- **表示** G:5–10,320–339,452–558。16pxのタイルを16列×12行、下48pxを状態欄に使う。getSprite は D:4,24 の色とドットを Canvas に展開し spriteCache に保持。drawMap は地形・人物・宝箱等を描画。renderBattle（1197–1274）は D:187 の MONSTER_SPRITES の draw を利用。resize はタッチ時に高さの55%を上限に縮尺を決める。
- **入力** G:279–317。keys は押下中、jp は新規押下。矢印/WASD、決定 Enter・空白・z、取消 Escape・x・Backspace。setupTouch は touchstart の座標で要素を取得し、終了・取消で解除。isDirOnce/isA/isB は touchPrev と比較。clearJP は各フレーム末に前回値を更新する。押下と解放が同一フレーム間に収まる場合の取りこぼしを試験したい。
- **音** G:13–116,120–275,1289–1295。audioCtx を遅延生成し playSound/sfx で効果音を合成。BGM.play → _playSong が BGM_SONGS の音符を順次処理し setTimeout で次へ進む。soundEnabled は yuusha_sound を参照。音の時間とフレーム数は別管理。

## 探索とイベント

D:369–485 の generateWorldMap → WORLD_MAP と MAPS、655 の WORLD_LOCATIONS を使う。G:589–654 の updateField はB、A、移動待ち、方向入力の順。行き先のボス・中ボスを先に判定。isWalkable（414–418）は世界で1・2、それ以外で1・3・4・9を遮る。成功時に座標更新、moveTimer=14、moveRepeat=10。壁では4フレーム待つ。

```mermaid
flowchart TD
  Step[onStep] --> Gate{世界の入口または屋内出口}
  Gate -->|あり| Move[transitionMap して return]
  Gate -->|なし| Roll{遭遇率とテーブル判定}
  Roll -->|当選| Fight[startBattle]
  Fight --> Swamp[世界の沼なら HP を最低1まで減らす]
  Roll -->|非当選| Swamp
```

- G:437–450,715–772。街なら lastTown と visitedTowns を更新。世界50×50は一歩6%、3街は0%、洞窟と城は10%（D:486,488,523,559,593,622）。世界は (10,44) からの距離で8未満、18未満、30未満、それ以上の4区分。D:680–687 の配列を一様抽選するため near の puyopuyo は遭遇時3/4。沼処理は戦闘開始後にも到達しうる。
- G:419–435,656–714。handleFieldAction は上下左右の隣接NPC、未撃破の隣接中ボス、足元の未開封箱の順。店・宿を振り分け、kingQuest は gotQuest を立てる。固定文または D:772 getNpcDialog にID・フラグ・レベルを渡す。箱は開封記録後に道具追加または装備を直接更新する。
- G:1275–1406,1535–1635。menu から戦闘外の道具・魔法、移動先選択、脱出、保存、音設定へ。openShop/updateShop は D:759 SHOPS と690–721の価格表を参照。所持金が足りれば差し引いて装備交換または道具追加、足りなければ会話後に店へ戻す。宿はマップ別料金を払い、暗転中にHP/MPを全回復する。

## 戦闘と成長

D:664–678 の MONSTERS はIDごとに name/hp/atk/def/spd/exp/gold/sprite と任意の magic/boss/sealOnly/sealMax を持つ。G:781–806 startBattle は定義を複製し currentHp、行動カーソル、msgQueue、timer、isBoss、midBossFlag を分けて持つ。G:808–966 updateBattle がメッセージ送りと次の行動を管理する。

```mermaid
flowchart TD
  encounter --> command
  command -->|攻撃| playerAct
  command --> spellSelect
  command --> itemSelect
  spellSelect -->|実行| playerAct
  itemSelect -->|実行| playerAct
  command --> run
  run -->|失敗| enemyAct
  run -->|成功| field
  playerAct -->|敵生存| enemyAct
  enemyAct -->|生存| command
  enemyAct -->|HP切れ| defeat
  defeat --> field
  playerAct -->|敵撃破| victory
  victory -->|通常| field
  victory -->|魔王| zomtTransition
  zomtTransition --> encounter
  victory -->|ゾムト| ending
```

- G:822–850 は4択を剰余4で循環。魔法・道具の選択中はBで command へ戻る。G:968–991 の通常攻撃で乱数を r（0以上1未満）とすると、ダメージは max(1, floor(攻撃力＋武器−敵防御/2＋5r−2))。sealOnly は無効。
- G:992–1064 と D:722–734。battleCastSpell はMP不足でも playerAct に進む。足りれば先に消費し、回復は不足分まで、攻撃は max(1, value＋floor(r×variance)−floor(敵防御/4))、分散省略時は0。封印は専用カウンタを進める。G:1065–1099 の battleUseItem はHP/MP回復時に上限を適用し1個削除。使用不可でも playerAct。
- G:1100–1139。逃走は isBoss なら失敗、他は乱数が 0.5＋速度差×0.05 未満なら成功。敵物理は装備込み防御を使い下限0。magic 持ちは敵定義の boss なら50%、それ以外30%で防御を使わず max(1, floor(攻撃力×0.8＋5r))。逃走の isBoss と敵定義の boss は区別する。
- G:1140–1196。battleVictory は経験値・金を加算、中ボスフラグと洞窟の ultima 等を処理。checkLevelUp は D:735 LEVEL_TABLE の次の閾値を満たす間Lv20まで更新し、全回復と learnLv 一致の魔法習得。敗北はG:945–958で決定後に全回復、金を半分に切り捨て、最後の街の世界座標へ戻る。
- G:875–944,1032–1059,1701–1754。魔王勝利で roucon 習得、ゾムトへ連戦。通常攻撃と攻撃魔法は通らず、D:676 は封印10回を指定。勝利で ending。演出後はタイトルへ。

## 保存と拡張の評価

G:1287,1812–1843。saveGame は player（装備・所持品・flags含む）、mapId、chestStates を JSON にして localStorage の yuusha_save に保存。loadGame は箱情報欠落時に空オブジェクトで復元。loadChestStates（435）は空。戦闘途中、会話、版番号は含まない。例外時はメッセージを出すが値の妥当性検査はない。音設定の初期読取（G:14）は別経路。保存拒否、旧形式、容量超過、同一オリジン内のキー衝突を試験する。

以下は設計候補であり未承認。難易度は変更が及ぶ経路数に基づく相対評価。

|候補・難度|接続位置と理由|回帰試験|
|---|---|---|
|問題生成・低|Dの戦闘表から独立して教科・難度から問題ID、文、選択肢を返す案|乱数固定で範囲、重複、正解数を検証|
|任意の算数・中〜高|G:822と1197の入力・描画を対で変更し専用phaseで回答待ち。968のHP更新前に一度だけ強化を適用する案|通常攻撃、連打、取消、封印無効、勝利報酬の重複防止|
|魔法・道具・高|G:1004,1077 の消費前に判断。1312の非戦闘処理とは適用範囲を分ける|MP不足、最後の1個、誤答、封印回数|
|依頼・宝箱・中|G:656 のフラグ・開封確定前で分岐。会話後の復帰先を保持|再訪、取消、保存後の再開|
|履歴・保護者画面・高|G:1812と別に問題ID、結果、試行時刻を管理する案。保存時点の整合と児童のデータ最小化が課題|古いセーブ、削除、破損、端末共有|
|街・高|G:403,495,1542 の地図・描画・購入を参考に星残高と配置を別管理|通行不能、二重購入、既存ゴールド不変|

## ライセンスと素材

LICENSE:1–21 は MIT、Copyright (c) 2026 勇者ものがたり。複製・改変・再配布等を許諾する条件として、複製または重要部分に著作権表示と許諾文を含める。無保証条項も含め原文を維持する。配布物にも同梱を確認する。

追跡ファイル中の独立画像は screenshots/ の4枚。実行時の絵は D:4–368 と G:321–339、楽曲・効果音は G:13–275 に記述。実行HTML・JSに外部画像・音源URLや独立音源の読み込みは見当たらない。個別素材の別ライセンスや制作経緯を示す一覧は確認できず、第三者の権利までは検証できない。公開前に原作者への出典確認、特にスクリーンショット再利用と楽曲の権利確認を残す。

## 関数索引

基準版の構文木から抽出。行リンク先は固定コミット。直接呼出欄は関数内で名前を静的に照合できる作品内関数・メソッド。匿名関数は行で示す。イベント登録、動的な受け渡し、ブラウザAPIは完全な呼出順を表さない。

### js/data.js

|行|関数|直接呼出（候補）|
|---|---|---|
|[188–196](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/data.js#L188)|MONSTER_SPRITES.puyopuyo.draw|—|
|[197–204](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/data.js#L197)|MONSTER_SPRITES.bat.draw|—|
|[205–216](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/data.js#L205)|MONSTER_SPRITES.goblin.draw|—|
|[217–228](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/data.js#L217)|MONSTER_SPRITES.skeleton.draw|—|
|[229–239](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/data.js#L229)|MONSTER_SPRITES.sorcerer.draw|—|
|[240–254](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/data.js#L240)|MONSTER_SPRITES.gargoyle.draw|—|
|[255–265](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/data.js#L255)|MONSTER_SPRITES.golem.draw|—|
|[266–282](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/data.js#L266)|MONSTER_SPRITES.darkKnight.draw|—|
|[283–308](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/data.js#L283)|MONSTER_SPRITES.demonLord.draw|—|
|[309–364](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/data.js#L309)|MONSTER_SPRITES.zomt.draw|—|
|[369–479](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/data.js#L369)|generateWorldMap|—|
|[772–889](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/data.js#L772)|getNpcDialog|—|

### js/game.js

|行|関数|直接呼出（候補）|
|---|---|---|
|[15–15](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L15)|ensureAudio|—|
|[16–27](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L16)|playSound|ensureAudio|
|[28–33](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L28)|sfx|playSound|
|[50–58](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L50)|BGM.play|this.stop、this._playSong|
|[59–63](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L59)|BGM.stop|—|
|[64–115](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L64)|BGM._playSong|ensureAudio|
|[114–114](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L114)|匿名|this._playSong|
|[283–283](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L283)|匿名|—|
|[284–284](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L284)|匿名|—|
|[286–300](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L286)|setupTouch|—|
|[287–294](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L287)|handle|—|
|[290–293](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L290)|匿名|—|
|[295–299](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L295)|匿名|—|
|[296–296](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L296)|匿名|handle|
|[297–297](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L297)|匿名|—|
|[298–298](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L298)|匿名|—|
|[302–306](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L302)|isDir|—|
|[307–311](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L307)|isDirOnce|—|
|[312–312](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L312)|isA|—|
|[313–313](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L313)|isB|—|
|[314–317](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L314)|clearJP|—|
|[315–315](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L315)|匿名|—|
|[316–316](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L316)|匿名|—|
|[321–339](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L321)|getSprite|—|
|[343–364](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L343)|Game.constructor|—|
|[366–376](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L366)|Game.init|this.loadChestStates|
|[378–382](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L378)|Game.newGame|this.init|
|[384–390](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L384)|Game.start|setupTouch、this.resize、loop|
|[387–387](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L387)|匿名|this.resize|
|[388–388](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L388)|loop|this.update、this.render、clearJP|
|[392–400](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L392)|Game.resize|—|
|[403–403](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L403)|Game.currentMap|—|
|[404–407](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L404)|Game.getBgmForMap|—|
|[408–413](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L408)|Game.getTile|this.currentMap|
|[414–418](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L414)|Game.isWalkable|this.getTile|
|[419–423](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L419)|Game.getNpcAt|this.currentMap|
|[422–422](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L422)|匿名|—|
|[424–428](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L424)|Game.getChestAt|this.currentMap|
|[427–427](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L427)|匿名|—|
|[429–431](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L429)|Game.isChestOpen|—|
|[432–434](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L432)|Game.openChest|—|
|[435–435](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L435)|Game.loadChestStates|—|
|[437–449](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L437)|Game.getEncounterTable|—|
|[452–462](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L452)|Game.drawTile|getSprite|
|[464–471](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L464)|Game.drawWindow|—|
|[473–478](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L473)|Game.drawText|—|
|[480–488](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L480)|Game.drawStatusBar|this.drawWindow、this.drawText|
|[490–493](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L490)|Game.drawSprite|getSprite|
|[495–556](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L495)|Game.drawMap|this.currentMap、this.getTile、this.drawTile、this.getChestAt、this.isChestOpen、this.drawSprite、this.getNpcAt|
|[559–574](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L559)|Game.updateTitle|isA、isDirOnce、BGM.play、sfx、BGM.stop、this.loadGame、this.newGame|
|[576–586](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L576)|Game.renderTitle|this.drawText、this.drawWindow|
|[589–654](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L589)|Game.updateField|isB、sfx、isA、this.handleFieldAction、isDirOnce、isDir、this.currentMap、this.startBattle、this.isWalkable、this.onStep|
|[656–713](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L656)|Game.handleFieldAction|this.currentMap、this.getNpcAt、sfx、this.openShop、getNpcDialog、this.showMessage、this.startBattle、this.getChestAt、this.isChestOpen、this.openChest|
|[715–752](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L715)|Game.onStep|this.transitionMap、this.currentMap、this.getEncounterTable、sfx、this.startBattle、this.getTile|
|[719–719](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L719)|loc|—|
|[733–733](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L733)|ex|—|
|[754–771](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L754)|Game.transitionMap|—|
|[757–770](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L757)|匿名|this.getBgmForMap、BGM.play|
|[769–769](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L769)|匿名|—|
|[773–778](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L773)|Game.renderField|this.drawMap、this.drawStatusBar|
|[781–806](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L781)|Game.startBattle|BGM.play|
|[808–966](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L808)|Game.updateBattle|isA、isDirOnce、sfx、this.battleAttack、this.battleSpellSelect、this.battleItemSelect、this.battleRun、isB、this.battleCastSpell、this.battleUseItem、this.battleVictory、this.battleEnemyTurn、this.battleDefeat、BGM.stop、BGM.play|
|[951–951](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L951)|loc|—|
|[968–990](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L968)|Game.battleAttack|sfx|
|[992–1002](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L992)|Game.battleSpellSelect|—|
|[1004–1063](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1004)|Game.battleCastSpell|sfx|
|[1065–1075](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1065)|Game.battleItemSelect|—|
|[1077–1098](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1077)|Game.battleUseItem|sfx|
|[1100–1117](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1100)|Game.battleRun|sfx|
|[1119–1138](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1119)|Game.battleEnemyTurn|sfx|
|[1140–1168](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1140)|Game.battleVictory|sfx、this.checkLevelUp|
|[1166–1166](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1166)|匿名|—|
|[1170–1173](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1170)|Game.battleDefeat|—|
|[1175–1195](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1175)|Game.checkLevelUp|sfx|
|[1197–1272](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1197)|Game.renderBattle|ms.draw、this.drawWindow、this.drawText|
|[1226–1226](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1226)|匿名|this.drawText|
|[1232–1234](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1232)|匿名|this.drawText|
|[1242–1250](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1242)|匿名|this.drawText|
|[1258–1262](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1258)|匿名|this.drawText|
|[1275–1310](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1275)|Game.updateMenu|isB、sfx、isDirOnce、isA、this.saveGame、BGM.stop、this.getBgmForMap、BGM.play、this.updateMenuSub|
|[1301–1301](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1301)|匿名|BGM.stop|
|[1312–1378](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1312)|Game.updateMenuSub|isDirOnce、sfx、isA、this.showMessage、this.warpToTown、this.escapeFromDungeon|
|[1325–1328](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1325)|匿名|—|
|[1334–1337](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1334)|匿名|—|
|[1345–1348](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1345)|匿名|—|
|[1363–1363](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1363)|匿名|—|
|[1380–1390](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1380)|Game.warpToTown|clearJP|
|[1392–1405](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1392)|Game.escapeFromDungeon|this.currentMap、sfx、this.transitionMap|
|[1407–1423](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1407)|Game.renderMenu|this.renderField、this.drawWindow、this.drawText、this.renderStatusSub、this.renderItemsSub、this.renderSpellsSub、this.renderEquipSub|
|[1412–1416](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1412)|匿名|this.drawText|
|[1425–1438](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1425)|Game.renderStatusSub|this.drawWindow、this.drawText、this.getNextExp|
|[1437–1437](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1437)|匿名|this.drawText|
|[1440–1443](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1440)|Game.getNextExp|—|
|[1445–1457](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1445)|Game.renderItemsSub|this.drawWindow、this.drawText|
|[1451–1455](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1451)|匿名|this.drawText|
|[1459–1473](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1459)|Game.renderSpellsSub|this.drawWindow、this.drawText|
|[1464–1471](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1464)|匿名|this.drawText|
|[1475–1482](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1475)|Game.renderEquipSub|this.drawWindow、this.drawText|
|[1485–1491](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1485)|Game.showMessage|—|
|[1493–1502](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1493)|Game.updateDialog|isA、sfx|
|[1504–1521](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1504)|Game.wrapText|—|
|[1523–1532](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1523)|Game.renderDialog|this.renderField、this.wrapText、this.drawWindow、this.drawText|
|[1530–1530](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1530)|匿名|this.drawText|
|[1535–1540](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1535)|Game.openShop|—|
|[1542–1576](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1542)|Game.updateShop|isB、sfx、isDirOnce、isA、this.showMessage|
|[1562–1562](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1562)|匿名|—|
|[1565–1565](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1565)|匿名|—|
|[1569–1569](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1569)|匿名|—|
|[1573–1573](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1573)|匿名|—|
|[1578–1599](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1578)|Game.renderShop|this.renderField、this.drawWindow、this.drawText|
|[1584–1595](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1584)|匿名|this.drawText|
|[1602–1634](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1602)|Game.updateInn|this.currentMap、isDirOnce、sfx、isA、this.showMessage、isB|
|[1612–1623](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1612)|匿名|sfx|
|[1616–1622](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1616)|匿名|—|
|[1618–1621](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1618)|匿名|this.showMessage|
|[1636–1644](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1636)|Game.renderInn|this.renderField、this.currentMap、this.drawWindow、this.drawText|
|[1647–1659](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1647)|Game.updateConfirm|isDirOnce、sfx、isA、isB|
|[1661–1668](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1661)|Game.renderConfirm|this.renderMenu、this.drawWindow、this.drawText|
|[1671–1685](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1671)|Game.updateWarpSelect|isDirOnce、sfx、isA、this.transitionMap、isB|
|[1678–1678](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1678)|loc|—|
|[1687–1698](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1687)|Game.renderWarpSelect|this.renderField、this.drawWindow、this.drawText|
|[1694–1696](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1694)|匿名|this.drawText|
|[1701–1753](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1701)|Game.updateEnding|isA、sfx、BGM.stop、BGM.play|
|[1710–1721](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1710)|匿名|BGM.play|
|[1717–1720](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1717)|匿名|—|
|[1755–1809](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1755)|Game.renderEnding|this.drawWindow、this.renderField、this.drawText|
|[1773–1773](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1773)|匿名|this.drawText|
|[1781–1781](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1781)|匿名|this.drawText|
|[1812–1826](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1812)|Game.saveGame|sfx、this.showMessage|
|[1828–1842](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1828)|Game.loadGame|this.showMessage、sfx|
|[1845–1860](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1845)|Game.updateFade|—|
|[1862–1867](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1862)|Game.renderFade|—|
|[1870–1884](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1870)|Game.update|this.updateFade、this.updateTitle、this.updateField、this.updateBattle、this.updateMenu、this.updateDialog、this.updateShop、this.updateInn、this.updateConfirm、this.updateWarpSelect、this.updateEnding|
|[1886–1900](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1886)|Game.render|this.renderTitle、this.renderField、this.renderBattle、this.renderMenu、this.renderDialog、this.renderShop、this.renderInn、this.renderConfirm、this.renderWarpSelect、this.renderEnding、this.renderFade|
|[1905–1908](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1905)|匿名|_game.start|
|[1914–1928](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1914)|DEBUG.goStartTown|_game.newGame、BGM.play|
|[1929–1943](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1929)|DEBUG.goLakeTown|_game.newGame、BGM.play|
|[1944–1959](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1944)|DEBUG.goPortTown|_game.newGame、BGM.play|
|[1962–1977](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1962)|DEBUG.goCave|_game.newGame、BGM.play|
|[1978–1982](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1978)|DEBUG.goCaveBoss|this.goCave|
|[1983–1998](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1983)|DEBUG.goDarkCastle|_game.newGame、BGM.play|
|[1999–2003](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L1999)|DEBUG.goCastleMidBoss|this.goDarkCastle|
|[2006–2010](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L2006)|DEBUG.fightCaveBoss|this.goCave、_game.startBattle|
|[2011–2015](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L2011)|DEBUG.fightCastleMidBoss|this.goDarkCastle、_game.startBattle|
|[2016–2033](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L2016)|DEBUG.fightDemonLord|_game.newGame、_game.startBattle、BGM.play|
|[2034–2061](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L2034)|DEBUG.fightZomt|_game.newGame、BGM.play|
|[2064–2085](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L2064)|DEBUG.showEnding|_game.newGame、BGM.stop、BGM.play|
|[2088–2097](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L2088)|DEBUG.maxLevel|—|
|[2098–2102](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L2098)|DEBUG.maxGold|—|
|[2103–2108](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L2103)|DEBUG.fullHeal|—|
|[2109–2115](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L2109)|DEBUG.bestEquip|—|
|[2116–2120](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L2116)|DEBUG.addItems|—|
|[2121–2156](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/js/game.js#L2121)|DEBUG.help|—|

### tests/data.test.js

|行|関数|直接呼出（候補）|
|---|---|---|
|[13–23](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L13)|loadGameData|—|
|[32–48](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L32)|匿名|—|
|[33–41](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L33)|匿名|—|
|[43–47](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L43)|匿名|—|
|[53–61](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L53)|匿名|—|
|[54–60](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L54)|匿名|—|
|[66–73](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L66)|匿名|—|
|[67–72](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L67)|匿名|—|
|[78–99](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L78)|匿名|—|
|[79–84](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L79)|匿名|—|
|[86–91](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L86)|匿名|—|
|[93–98](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L93)|匿名|—|
|[104–117](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L104)|匿名|—|
|[105–111](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L105)|匿名|—|
|[113–116](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L113)|匿名|—|
|[122–140](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L122)|匿名|—|
|[123–125](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L123)|匿名|—|
|[127–132](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L127)|匿名|—|
|[134–139](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L134)|匿名|—|
|[145–160](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L145)|匿名|—|
|[146–159](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L146)|匿名|—|
|[165–203](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L165)|匿名|—|
|[166–173](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L166)|匿名|—|
|[175–179](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L175)|匿名|—|
|[181–189](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L181)|匿名|—|
|[191–202](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L191)|匿名|—|
|[208–230](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L208)|匿名|—|
|[211–214](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L211)|匿名|—|
|[216–219](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L216)|匿名|—|
|[221–224](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L221)|匿名|—|
|[226–229](https://github.com/ashoji/tale-of-yusha/blob/2825908e2147ee07676ee6d88a91548c16bfdf03/tests/data.test.js#L226)|匿名|—|
