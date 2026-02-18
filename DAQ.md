# CAEN
## main
基本的に値を書き換えて実際に使うのはこっち。<br>
変数の宣言時にconstから始まっている部分を書き換えて使う。foldername、fin_name、fout_name、info_name、exfin_nameは実際の使用環境に合わせて弄ること。
## Convert_CAENbinROOT
### 戻り値
**int型**
### 引数
1. **TString型 infilename**
2. **TString型 outfilename(Default="")**
3. **TString型 Infofilename(Default="")**
4. **int型 ADCmin(Default=0)**
5. **int型 ADCmax(Default=230)**
6. **int型 ADCtailmin(Default=50)**
7. **int型 Pedestalpoints(Default=50)**
### 機能
入力されるバイナリファイル(ファイル名:infilename)をrootファイル(ファイル名:outfilename)に出力する。outfilenameが空かデフォルト("")であるとき、自動的に出力ファイル名を決定する。また変換の過程を出力する。(ファイル名:Infofilename)<br>
積分範囲は全体積分の開始位置(ADCmin)、終了位置(ADCmax)、部分積分の開始位置(ADCtailmin)を指定でき、デフォルトではそれぞれ0 ns、230 ns、50 nsになる。<br>
ペデスタルの計算範囲(Pedestalpoints)はデフォルトでは50点使用する。
戻り値はエラー時に-1、正常終了時に0を返す。
## extract_channel
### 戻り値
**int型**
### 引数
1. **TString型 infilename**
2. **int型 targetChNo**
3. **TString型 outfilename(Default="")**
### 機能
Convert_CAENbinROOTの出力ファイル(ファイル名:infilename)を入力し、指定したチャンネル(targetChNo)のみ抜き出して、rootファイル(ファイル名:outfilename)を出力する。<br>
outfilenameが空かデフォルトの時、出力ファイル名は自動的に決まる(例:xxxx.root -> xxxx_targetChNo.root、targetChNoの部分はtargetChNoの値)。
## ForExtract_Channel
### 戻り値
**なし**
### 引数
1. **TString型 infilename**
2. **int型 max**
3. **int型 min(Default=1)**
### 機能
入力ファイル(infilename)からextract_channelを用いてチャンネルを連続して抜き出す(チャンネル範囲の数だけファイルが追加でできる)。<br>
抜き出すチャンネルの範囲は最大値(max)と最小値(min)で指定する。(CAENは最小が0なので指定必須)

# テクノAP
extract_channelとForExtract_Channelに関してはCAEN側と大まかな仕様が共通なので省略。<br>
ただし実行にはKR_math.ccのincludeが必須(14行目参照)。github上ではadditional_includeに存在。
## main
基本的に値を書き換えて実際に使うのはこっち。<br>
変数の宣言時にconstから始まっている部分を書き換えて使う。foldername、fin_name、fout_name、info_name、exfin_nameは実際の使用環境に合わせて弄ること。
## Convert_TechbinROOT
名前、内部の処理がConvert_CAENbinROOTと異なるが、戻り値、引数は同一、機能は大体共通。