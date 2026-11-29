# お部屋3D（家具配置）

- `index.html` … 3Dの部屋（three.js）。スマホのブラウザで動く
- `layout.json` … 公開側の家具リスト。Claudeが家具を追加・移動するときはここを書き換える
  - 追加：`items` に `{id,t,n,w,d,h,c,x,z,r,rev}` を足す（w/d/hはcm、x/zはm、rは度）
  - 移動・変更：同じidで `rev` を1つ上げる（各スマホの配置より優先される）
  - 削除：同じidで `"del":true` と `rev` を上げる
- t（形）：bed / sofa / table / chair / tv / tvstand（w=TV幅・d=土台奥行・h=TV上端） / drum（ドラム式洗濯機） / rug / plant / box

## 物件を足すとき
- properties/<id>.json を作る（間取り図の画像px座標で floors / walls / fixtures / rails / stairs、s＝m/px、detail＝物件情報）
- properties/index.json の list に {id,name,info} を足す
- 家具の位置は layout.json の各家具の pos.<物件id>。無い物件では建物の右側に並ぶ
- 公開ページなので建物名・番地・募集ページのURLは入れない
