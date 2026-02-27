# Getter(ゲッター)とSetter(セッター)
あるクラスなどのパラメータを取得するのがGetter、変更(上書き)するのがSetterである。
GetterとSetterは一般的にクラスなどのパラメータの取得、変更を行う関数のことである。<br>
あるクラスなどのパラメータを取得するのがGetter、変更(上書き)するのがSetterである。
<br>
<br>
# ROOTにおけるGetterとSetter
ROOTにおいては原則としてGetterとSetterの関数名は規格化されている。
## Getter
Getterの関数名は多くの場合GetXXXYYYという形で実装されている。XXXとYYYはクラスが持つパラメータである。パラメータ名は大概の場合一文字目だけ大文字である(略語などは全部大文字の場合もある)。<br>
例えばあるクラスのタイトルを取得するGetterは
> GetTitle()

という形で実装されている。ほかの例としてラベル(Label)の文字サイズ(Size)を取得するGetterは
> GetLabelSize()

という形で実装されている。
## Setter
Setterの関数名は多くの場合SetXXXYYYという形で実装されている。XXXとYYYはクラスが持つパラメータである。パラメータ名は大概の場合一文字目だけ大文字である(略語などは全部大文字の場合もある)。<br>
例えばあるクラスのタイトル(Title)を設定するSetterは新たに設定するタイトルをtttとすると
> SetTitle(ttt)

という形で実装されている。ほかの例としてラベル(Label)の文字サイズ(Size)を設定するSetterは新しい文字サイズをxxxとすると
> SetLabelSize(xxx)

という形で実装されている。