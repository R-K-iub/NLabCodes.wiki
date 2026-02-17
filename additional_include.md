# KR_math
## HeapSort
### 戻り値
**vector\<int>**
### 引数
1. **vector\<double>  MainVec**
2. **vector\<double>  SubVec**
3. **bool型  udFlag (Default = false)**(省略可)
### 機能
MainVecに対してHeapSortを実行し、並び替え後のindexをvectorで返す。MainVecにおいて同値の部分については、SubVecの値を用いて並び替える。<br>
また、udFlagの値によって昇順、降順を切り替える。(デフォルトは昇順)

# ROOT_File_Manipulation
## WriteTF1
### 戻り値
**なし**
### 引数
1. **TFile*型 fp**もしくは**TString型 fpn**
2. **TF1*型 f**
### 機能
TF1*型fをROOTファイル(ポインタで指定(fp)もしくはファイル名で指定(fpn))に書き込む。<br>
ファイルを開けない、あるいは存在しない場合エラーログ出力。
## WriteCalibFunction
### 戻り値
**なし**
### 引数
1. **TFile\*型 fp**もしくは**TString型 fpn**
2. **TF1\*型 f**
### 機能
TF1*型fをROOTファイル(ポインタで指定(fp)もしくはファイル名で指定(fpn))に書き込む。<br>
書き込みと同時にfの名前をCalibration_Functionに変更。<br>
ファイルを開けない、あるいは存在しない場合、エラーログ出力。
## ReadTF1
### 戻り値
**TF1*型**
### 引数
1. **TFile\*型 fp**
2. **TString型 fname**
### 機能
ROOTファイルfp内に存在する名前がfnameのTF1*を取得する。取得できなかった場合、エラーログ出力。
## ReadCalibFunction
### 戻り値
**TString型**
### 引数
1. **TFile\*型 fp**
### 機能
ROOTファイルfp内に存在する名前がCalibration_FunctionのTF1\*を取得する。取得できなかった場合、エラーログ出力。<br>
出力されるテキストのフォーマットは「A\*ADC+B」となる。
## ReadCalibFunctionTF1
### 戻り値
**TF1\*型**
### 引数
1. **TFile\*型 fp**
### 機能
ROOTファイルfp内に存在する名前がCalibration_FunctionのTF1\*を取得する。取得できなかった場合、エラーログ出力。<br>
ReadCalibFunctionと違い、TF1\*の形式で値を返す。