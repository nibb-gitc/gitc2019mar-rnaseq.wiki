## case2

prepDE.py は python 2.7 環境のみで動作します。受講生用の端末ではpython3.x系統が準備されているため、そのままでは動きません。

この場合、以下のコマンドを使用して python2.7 環境をインストールする必要があります。

$ conda create -n py27 python=2.7 anaconda
（途中で [y]/n という選択肢がでてくるので yを押す）

$ conda activate py27 

で、(py27) $ のようにコマンド入力が変化します。この状態で、

(py27) $ python prepDE.py -i stringtie_count

を実行してください。

py27をもとに戻すには、 

 $ conda deactivate 

と入力してください。