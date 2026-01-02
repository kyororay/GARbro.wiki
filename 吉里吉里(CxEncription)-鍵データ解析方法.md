【下準備】  
バニラソフト（認証回避等のパッチ等を当てていないソフト）で  
pluginフォルダ内のtpmファイル以外を削除してexeを実行  
プラグインの読み込みに失敗してエラーダイアログが表示されるので、  
そこでタスクマネージャーでダンプファイル生成  
  
【解析順序】  
ControlBlock ⇒ m_mask, m_offset ⇒ Order  
  
【解析手順】  
============== m_mask(xx xx xx xx), m_offset(yy yy yy yy) ==============  
base_offsetを計算するためのメンバ変数  
KiriKiriCx.csでの演算内容は下記の通り  
  
uint GetBaseOffset (uint hash)  
{  
　　return (hash & m_mask) + m_offset;  
}  
  
x86アセンブラでは、  
eaxレジスタの場合：81 E0 xx xx xx xx 81 C0 yy yy yy yy 検索用：「81,E0,\*,\*,0,0,81,C0,\*,\*,0,0」  
ebxレジスタの場合：81 E3 xx xx xx xx 81 C3 yy yy yy yy 検索用：「81,E3,\*,\*,0,0,81,C3,\*,\*,0,0」  
ecxレジスタの場合：81 E1 xx xx xx xx 81 C1 yy yy yy yy 検索用：「81,E1,\*,\*,0,0,81,C1,\*,\*,0,0」（このケースが多い）  
edxレジスタの場合：81 E2 xx xx xx xx 81 C2 yy yy yy yy 検索用：「81,E2,\*,\*,0,0,81,C2,\*,\*,0,0」  
espレジスタの場合：81 E4 xx xx xx xx 81 C4 yy yy yy yy 検索用：「81,E4,\*,\*,0,0,81,C4,\*,\*,0,0」  
ebpレジスタの場合：81 E5 xx xx xx xx 81 C5 yy yy yy yy 検索用：「81,E5,\*,\*,0,0,81,C5,\*,\*,0,0」  
esiレジスタの場合：81 E6 xx xx xx xx 81 C6 yy yy yy yy 検索用：「81,E6,\*,\*,0,0,81,C6,\*,\*,0,0」  
ediレジスタの場合：81 E7 xx xx xx xx 81 C7 yy yy yy yy 検索用：「81,E7,\*,\*,0,0,81,C7,\*,\*,0,0」（このケースが多い）  
なので、ダンプファイル内で探す  
間に演算レジスタの初期化が挟まっているケースもあるので  
81 E7 xx xx xx xx 33 C0 81 C7 yy yy yy yy ⇒ xor eax, eax が間に挟まっている  
81 E7 xx xx xx xx 33 DB 81 C7 yy yy yy yy ⇒ xor ebx, ebx が間に挟まっている  
81 E7 xx xx xx xx 33 C9 81 C7 yy yy yy yy ⇒ xor ecx, ecx が間に挟まっている  
81 E7 xx xx xx xx 33 D2 81 C7 yy yy yy yy ⇒ xor edx, edx が間に挟まっている（このケースが多い）  
検索用：  
「81,E7,\*,\*,0,0,33,C0,81,C7,\*,\*,0,0」  
「81,E7,\*,\*,0,0,33,DB,81,C7,\*,\*,0,0」  
「81,E7,\*,\*,0,0,33,C9,81,C7,\*,\*,0,0」  
「81,E7,\*,\*,0,0,33,D2,81,C7,\*,\*,0,0」  
の可能性もある  
  
m_mask, m_offsetは13bit目以降の値は0なので、それを加味して検索するといいかも  
  
サブルーチンの初めにebx, ebp, esiの順にpushするので、53 55 56("SUV")が直前にあるのも特徴  
  
  
============== PrologOrder(new Byte[] { 0～2の連番の順序入れ替え }) ==============  
============== OddBranchOrder(new Byte[] { 0～5の連番の順序入れ替え }) ==============  
============== EvenBranchOrder(new Byte[] { 0～7の連番の順序入れ替え }) ==============  
作成されたプログラムの構造は下記の通り  
program.EmitNop (5)　　　　　　　　　　　// 57 56 53 51 52  
program.Emit (CxByteCode.MOV_EDI_ARG, 4) // 8B 7C 24 18  
EmitBody (program, stage)　　　　　　　　// ⇒ ここの構造がOrderで決まる  
program.EmitNop (5)　　　　　　　　　　　// 5A 59 5B 5E 5F  
program.Emit (CxByteCode.RETN);　　　　　// C3  
  
ダンプファイル内で  
57 56 53 51 52 8B 7C 24 18 ～ 5A 59 5B 5E 5F C3  
の領域を探す  
  
ゲーム起動後に読み込まれるファイルの順序と、ダンプで見つけたプログラムの順序は対応する  
見つけたプログラムからコードテキストを作成し、Orderの全網羅解析を行う(1ファイル1時間ほどかかる)  
※「startup.tjs」がゲーム起動後最初に読み込まれる  
※tjsファイルの読み込み順序はexeの起動オプション「 -forcelog」を付加することで生成されるログから確認可能  
  
Orderの候補が200通りほどに絞れるので、全通りでアンパックを行い正解のOrderを見つける  
  
吉里吉里Zでは、暗号化されてないstartup.tjs（内容は"TJS2100"から始まる）と暗号化されているstartup.tjsの2つが存在  
上記解析は暗号化されているstartup.tjsに対して行う  
  
============== ControlBlock(4096バイト) ==============  
<吉里吉里2>  
tmpファイル内で" Encryption control block -- "から始まるデータ(4096バイト)を抽出  
抽出したデータに対してビット反転させて4バイトずつに区切ったものがControlBlockのデータ  
  
<吉里吉里Z>  
ダンプファイル内にControlBlockが存在する  
「Insufficient code space bad allocation」を検索し、  
その直前4096バイトに対してビット反転させたのがControlBlock  
  
  
============== TpmFileName ==============  
tmpファイルの相対パス（"plugin\妹恋！.tpm"みたいな感じ）を指定すれば、  
tmpファイルからControlBlockを自動生成してくれる  
  
  
  

【参考】
|  | Prolog | Even | Odd |
| ---- | :--- | :--- | :--- |
| 0 | B8 xx xx xx xx | F7 D0 | 51 89 D9 83 E1 0F D3 E8 59 |
| 1 | 8B C7 | 48 | 51 89 D9 83 E1 0F D3 E0 59 |
| 2 | BE xx xx xx xx 8B 86 xx 0x 00 00 | F7 D8 | 01 D8 |
| 3 |  | 40 | F7 D8 01 D8 |
| 4 |  | BE xx xx xx xx 25 FF 03 00 00 8B 04 86 | 0F AF C3 |
| 5 |  | 53 89 C3 81 E3 AA AA AA AA 25 55 55 55 55 D1 EB D1 E0 09 D8 5B | 29 D8 |
| 6 |  | 35 xx xx xx xx |  |
| 7 |  | 05 xx xx xx xx or 2D xx xx xx xx |  |