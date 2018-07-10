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
如果於OpenCV 3.2開啟<code>WITH_LAPACK</code>，以及使用LAPACK作為[OpenBLAS](http://www.openblas.net/)則需安裝下列套件（[ATLAS](https://sourceforge.net/projects/math-atlas/)可用於LAPACK）．

要使用OpenBLAS，需安裝下列套件。

```
sudo apt-get -yV install libopenblas-dev
sudo apt-get -yV install liblapacke-dev
```

要使用ATLAS，需安裝下列套件。

```
sudo apt-get install libatlas-base-dev
sudo apt-get install liblapacke-dev
```

---

<a name="opencv_install_ubuntu1604"></a>
### 安裝OpenCV
#### 取得源碼
<https://github.com/opencv/opencv/releases/tag/3.3.0>從中下載並將opencv-3.3.0.tar.gz解壓縮
```
wget https://github.com/opencv/opencv/archive/3.3.0.tar.gz
tar xfvz opencv-3.3.0.tar.gz
```

#### 執行CMake
<https://gist.github.com/atinfinity/e049ba0d4f0e85ad36b06d08602d346c>參照此鏈結執行CMake取得Makefile

#### 建置
```
make -j6
```

#### 安裝
```
sudo make install
```

#### 執行ldconfig
```
sudo ldconfig
```

---

<a name="checking_ubuntu1604"></a>
### 運行檢查
#### 範例程式
```C++
#include <opencv2/core.hpp>
#include <opencv2/imgcodecs.hpp>
#include <opencv2/highgui.hpp>
#include <iostream>

int main(int argc, const char* argv[])
{
  // 由檔案讀取資料
  cv::Mat src = cv::imread("lena.jpg", cv::IMREAD_COLOR);

  // 若讀取影像失敗，則輸出錯誤訊息並結束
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

#### 編譯範例程式
> g++ test.cpp -I/usr/local/include/opencv2 -I/usr/local/include/opencv -L/usr/local/lib -lopencv_core -lopencv_imgcodecs -lopencv_highgui

> 本頁面翻譯自  [atinfinity/lab](https://github.com/atinfinity/lab) 之 [Jetson TX2環境でのOpenCVビルド](https://github.com/atinfinity/lab/wiki/Jetson-TX2%E7%92%B0%E5%A2%83%E3%81%A7%E3%81%AEOpenCV%E3%83%93%E3%83%AB%E3%83%89#opencv-33)