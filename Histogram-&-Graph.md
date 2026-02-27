![alt](https://root.cern.ch/doc/master/gpad_canvas.png)
[CERN ROOT:TCanvas Class Reference](https://root.cern.ch/doc/master/classTCanvas.html)より

ROOTにおいて図(ヒストグラムとグラフ)を構成する要素について説明する。
# TCanvas
図においては一番外側にあたり、大概の場合、ヒストグラムやグラフが表示されているウィンドウ自体を指す。<br>
分割することができ、分割後の一つ一つが次に述べるTPadにあたる。例えばTCanvasを2*2に分割した場合、4つのTPadができる。分割を行わない場合、1つのTPadが自動的に存在する。

# TPad
図においてはTCanvasの1つ内側にあたり、ヒストグラムやグラフが表示されている部分=グラフエリアを指す(ヒストグラムやグラフそのもの、タイトルや軸、軸タイトル等も含む)。
<br>
# ヒストグラム(THxx)
ヒストグラムは一般的に知られているものと同様に、ある特定のデータを区間(ビン)ごとに区切って、各区間の個数や数値のばらつきを棒グラフに似た形の図で表現するグラフである。<br>
ヒストグラムのクラスの名前はその次元とビンに格納できる値の型で区別される。ここでヒストグラムに属する例をいくつか示す。
## 一次元ヒストグラム(TH1D)
TH1Dは一次元ヒストグラムであり、ビンには小数も格納できる。上の図左のようなヒストグラムがこれ。
## 二次元ヒストグラム(TH2D)
TH2Dは二次元ヒストグラムであり、ビンには小数も格納できる。上の図右のようなヒストグラムがこれであり、一次元ヒストグラムと違い、多くの場合色や等高線で値の大小を表現する。
<br>
# グラフ(TGraph、TErrorGraph)
![alt](https://root.cern.ch/doc/master/pict1_TGraph_001.png)
[CERN ROOT:TGraph Class Reference](https://root.cern.ch/doc/master/classTGraph.html)より

ROOTにおけるグラフはベースが棒グラフであるヒストグラムと違い、グラフエリア上に点をプロットするグラフである。TGraphは誤差なしのグラフ、TGraphErrorは誤差ありのグラフである。Draw時のオプションで点同士を線で繋ぐかなどを設定できる。