<h2><img src="https://github.com/Siv3D/OpenSiv3D/blob/master/doc/siv3d_icon_48.png?raw=true" align="absmiddle"></a> Siv3D Package Installer</h2>
| プラットフォーム | バージョン | 更新日 | 必要環境 |
|:---------------:|:---------------:|:-------------:|:------------------------------|
| Windows | <a href="http://siv3d.jp/downloads/Siv3D/latest/Siv3D(August2016v2)Installer.exe">:arrow_down: August 2016 v2</a> | 2016.9.14 | Windows 7 SP1 / 8.1 / 10<br>Visual C++ 2015 Update 3 |
管理者権限が不要な手動セットアップ Package や旧バージョンは [こちら](https://github.com/Siv3D/Reference-JP/wiki/ダウンロードとインストール(手動セットアップ))

## 1. Install Siv3D
- Run Siv3D Package INstaller  
- After installation, Press "Finish", and reboot your computer  

  <img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/siv3d/Installer-1.png?raw=true" width="399" height="296">

## 2. Create a New Siv3D Project
- Launch Visual Studio 2015, select | File | → | New Project |

- Select | Siv3D(August2016v2) | in | ▼Templates | → | ▼Visual C++ |

-  Enter your project name and press | OK |.　<a href="https://github.com/Siv3D/Reference-JP/wiki/インストール時のトラブルシューティング" target="_blank">:warning: 作成に失敗する場合</a> 

- The following exmaple code is already preapred in Main.cpp. Build it and run it.　<a href="https://github.com/Siv3D/Reference-JP/wiki/インストール時のトラブルシューティング" target="_blank">:warning: Main.cpp が見つからない、ビルドに失敗する場合</a>

```cpp
# include <Siv3D.hpp>

void Main()
{
	const Font font(30);

	while (System::Update())
	{
		font(L"ようこそ、Siv3D の世界へ！").draw();

		Circle(Mouse::Pos(), 50).draw({ 255, 0, 0, 127 });
	}
}
```
おめでとうございます！最初の Siv3D プログラムが動きました :satisfied:  


#### :recycle: アンインストール方法
Siv3D をパソコンから削除するには
- Siv3D August 2016 以降は、コントロールパネルの「プログラムのアンインストール」から該当バージョンをアンインストールします
- それ以前のバージョンでは、Siv3D Package フォルダにある Siv3D_Uninstall.wsf スクリプトを実行します
