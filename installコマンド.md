
install(TARGETS <target>... [...])  
install(IMPORTED_RUNTIME_ARTIFACTS <target>... [...])  
install({FILES | PROGRAMS} <file>... [...])  
install(DIRECTORY \<dir\>... [...])  
install(SCRIPT \<file\> [...])  
install(CODE \<code\> [...])  
install(EXPORT \<export-name\> [...])  
install(RUNTIME_DEPENDENCY_SET \<set-name\> [...])  
  
-----------------  
共通オプション  
  
DESTINATION  
	インストール先のディレクトリを指定する.  
	相対パス, 絶対パスの両方を指定可能. 相対パスを指定した場合, CMAKE_INSTALL_PREFIXからの相対パスとなる.  
	  
PERMISSIONS  
	インストールファイルのパーミッションを指定する.  
	OWNER_READ, OWNER_WRITE, OWNER_EXECUTE  
	GROUP_READ, GROUP_WRITE, GROUP_EXECUTE  
	WORLD_READ, WORLD_WRITE, WORLD_EXECUTE  
	SETUID, SETGID  
	  
CONFIGURATIONS  
	ビルド設定(Release, Debugなど)毎にinstallルールを設定する.  
	`CONFIGURATIONS ---`を設定後に分岐が有効になる.  
	  
COMPONENT  
	installルールに関連するコンポーネント名を指定する. `runtime`や`development`など  
	component-specific installation -> 特定のコンポーネント名のみをインストールする.  
	full installation -> すべてのコンポーネント名をインストールする.  
	ただし、EXCLUDE_FROM_ALLが付与されているコンポーネント名は除外される.  
	コンポーネント名のデフォルトはCMAKE_INSTALL_DEFAULT_COMPONENT_NAMEによって制御されている.  
	  
EXCLUDE_FROM_ALL  
	ver >= 3.6  
	full installation, component-specific installationから特定のコンポーネントを除外する.  
	  
RENAME  
	オリジナルのファイル名をインストール時にリネームする.  
	  
	  
OPTIONAL  
	インストール予定のファイルが存在しない場合、エラー扱いにしない.  
	  
※ ver >= 3.1 よりインストールファイルは、インストール中に表示される.  
CMAKE_INSTALL_MESSAGEで制御する.  
  
※ ver >=3.11よりインストールファイルのパス中に存在しないディレクトリは暗黙的に作成される. 作成されるディレクトリのパーミッションは, CMAKE_INSTALL_DEFAULT_DIRECTORY_PERMISSIONSによって制御する.  
  
  
------------------------  
Installing Targets  
  
install ( TARGETS targets... [EXPORT <export-name>]  
           [RUNTIME_DEPENDENCIES args... | RUNTIME_DEPENDENCY_SET \<set-name\>]  
           [ [ARCHIVE | LIBRARY | RUNTIME | OBJECTS | FRAMEWORK | BUNDLE |  
             PRIVATE_HEADER | PUBLIC_HEADER | RESOURCE]  
             [DESTINATION \<dir\>]  
             [PERMISSIONS permissions...]  
             [CONFIGURATIONS [Debug | Release | ... ]]  
             [COMPONENT \<component\>]  
             [NAMELINK_COMPONENT \<component\>]  
             [OPTIONAL]  [EXCLUDE_FROM_ALL]  
             [NAMELINK_ONLY | NAMELINK_SKIP]  
            ] [...]  
            [INCLUDES DESTINATION [\<dir\> ...]]  
            )  
              
  
ARCHIVE  
	・static-lib (FRAMEWORKが付与されたとき, macOSは除外)  
	・DLL import libraies (.lib on windows)  
	・linker import file On AIX with ENABLE_EXPORTS  
	  
LIBRARY  
	・shared lib (DLLsは除外 RUNTIMEを見るように)  
	・macOSにおけるFRAMEWORK  
	  
RUNTIME  
	・executables(実行ファイル) (macOSでMACOSX_BUNDLEつきは除く. BUNDLEをみるように)  
	・DLLS (*.dll on windows) ARCHIVEでimport lib(*.lib)を同伴させること.  
	  
OBJECTS  
	※ver >= 3.9  
	・object librariesに関連するオブジェクトファイル  
	  
FRAMEWORK  
	・FRAMEWORKつきのstatic-lib, shared-libがmacOSでFramework扱いされる.  
	  
BUNDLE  
	・MACOSX_BUNDLEつきの実行ファイルがmacOSでBundle扱いされる.  
	  
PUBLIC_HEADER  
	・Appleプラットフォーム以外で, ライブラリに関連するpublic-headerが  
	PUBLIC_HEADERによって指定されたパスにインストールされる.  
	・ここでの規定は, AppleプラットフォームにおけるFrameworkライブラリは対象外  
	  
PRIVATE_HEADER  
	・PUBLIC_HEADERと似た感じ  
	  
RESOURCE  
	・PUBLIC_HEADERとPRIVATE_HADERと似た感じ  
	  
  
実行ファイル・静的ライブラリ・動的ライブラリについては、DESTINATIONを指定する  
必要はない。その場合、デフォルトのパスへインストールされる.  
  
| Target Type | GNUInstallDirs Variable | Built-In Default | 
|:-- | :-- | :-- | 
| RUNTIME | ${CMAKE_INSTALL_BINDIR} | bin |
| LIBRARY | ${CMAKE_INSTALL_LIBDIR} | lib | 
| ARCHIVE | ${CMAKE_INSTALL_LIBDIR} | lib |
| PRIVATE_HEADER | ${CMAKE_INSTALL_INCLUDEDIR} | include | 
| PUBLIC_HEADER | ${CMAKE_INSTALL_INCLUDEDIR} | include | 

