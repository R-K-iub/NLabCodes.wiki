# CAEN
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
## main

# テクノAP
## ForExtract_Channel
## main