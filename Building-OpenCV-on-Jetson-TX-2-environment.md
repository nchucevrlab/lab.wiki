於Jetson TX2上建置 OpenCV 環境
-----

- [OpenCV 3.3](#opencv3.3)

---

<a name="opencv3.3"></a>
## OpenCV 3.3
- [安裝套件](#pkg_install_ubuntu1604)
- [安裝OpenCV](#opencv_install_ubuntu1604)
- [動作確認](#checking_ubuntu1604)

<a name="pkg_install_ubuntu1604"></a>
### 安裝套件
使用<code>apt-get</code>指令安裝各種需要的套件

#### 開發工具安裝
```
sudo apt-get -yV install cmake
sudo apt-get -yV install libeigen3-dev
```

#### 圖形介面架構函式關連
```
sudo apt-get -yV install libgtk-3-dev
sudo apt-get -yV install qt5-default
sudo apt-get -yV install freeglut3-dev
sudo apt-get -yV install libvtk6-qt-dev
```

#### 平行運算函式關連
```
sudo apt-get -yV install libtbb-dev
```

#### 影像格式函式關連
```
sudo apt-get -yV install libjpeg-dev
sudo apt-get -yV install libjasper-dev
sudo apt-get -yV install libpng++-dev
sudo apt-get -yV install libtiff-dev
sudo apt-get -yV install libopenexr-dev
sudo apt-get -yV install libwebp-dev
```

#### 其他
```
sudo apt-get -yV install libhdf5-dev
```

#### Python關連
```
sudo apt-get -yV install libpython2.7-dev
sudo apt-get -yV install libpython3.5-dev
sudo apt-get -yV install python-numpy python-scipy python-matplotlib
sudo apt-get -yV install python3-numpy python3-scipy python3-matplotlib
```

#### 備註
OpenCV 3.2から追加された<code>WITH_LAPACK</code>を有効し，LAPACK implementationとして[OpenBLAS](http://www.openblas.net/)を使う場合は以下のパッケージをインストールする必要があります（LAPACK implementationとして[ATLAS](https://sourceforge.net/projects/math-atlas/)も利用できるようです）．

OpenBLASを使う場合は以下の手順でパッケージをインストールできます。

```
sudo apt-get -yV install libopenblas-dev
sudo apt-get -yV install liblapacke-dev
```

また，ATLASを使う場合は以下の手順でパッケージをインストールできます。

```
sudo apt-get install libatlas-base-dev
sudo apt-get install liblapacke-dev
```

---

<a name="opencv_install_ubuntu1604"></a>
### OpenCVのインストール
#### ソースの入手
<https://github.com/opencv/opencv/releases/tag/3.3.0>からopencv-3.3.0.tar.gzを入手して展開する
```
tar xfvz opencv-3.3.0.tar.gz
```

#### CMakeの実行
<https://gist.github.com/atinfinity/e049ba0d4f0e85ad36b06d08602d346c>を参考にCMakeを実行してMakefileを生成する

#### ビルド
```
make -j6
```

#### インストール
```
sudo make install
```

#### ldconfigの実行
```
sudo ldconfig
```

---

<a name="checking_ubuntu1604"></a>
### 動作確認
#### サンプルプログラム
```C++
#include <opencv2/core.hpp>
#include <opencv2/imgcodecs.hpp>
#include <opencv2/highgui.hpp>
#include <iostream>

int main(int argc, const char* argv[])
{
  // 画像データをファイルから読み込む
  cv::Mat src = cv::imread("lena.jpg", cv::IMREAD_COLOR);

  // 画像の読み込みに失敗したらエラー終了する
  if(src.empty())
  {
    std::cerr << "Failed to open image file." << std::endl;
    return -1; 
  }

  cv::namedWindow("image", cv::WINDOW_AUTOSIZE);
  cv::imshow("image", src);
  cv::waitKey(0);
  cv::destroyAllWindows();

  return 0;
}
```

#### サンプルプログラムのコンパイル
> g++ test.cpp -I/usr/local/include/opencv2 -I/usr/local/include/opencv -L/usr/local/lib -lopencv_core -lopencv_imgcodecs -lopencv_highgui