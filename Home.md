Welcome to the wasan wiki!

和算に含まれる図形問題の画像データから問題を構成する要素の文字、図形を抽出した上で、図形の特徴図形を行うことで、問題を分類するアルゴリズムの開発を行っています。
このgithubにあげたコードは主にデータから図形データの抽出を行う為の前処理で、PDFをPNGに変換し、ハフ変換を利用してページの角度の調整までを行えます。
文字、図形の検出は以下のURLを参考にしました。
https://scikit-image.org/docs/dev/auto_examples/features_detection/plot_blob.html
https://github.com/TheLaueLab/blob-detection/blob/master/blob.py
文字の認識率を調べるために以下のURLを参考にしました。
https://github.com/KyotoSunshine/CNN-for-handwritten-kanji