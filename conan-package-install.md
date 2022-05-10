### visual studio env

```markdown
# visual studio 2019
1. Python3 (windows) 環境構築後
pip3 install conan

2. ※ Visual Studio 2019 拡張機能 conan install

3. git clone git@github.com:takkii/himekuri2_win.git

4. cd GitHub/himekuri2_win/himekuri2_win

5. mkdir build && cd build

6. conan install ..

# visual studio 2022

pip3 install conan

conan install .

conan remove boost

※ 1.73.0を消す

# 共通

7. cp ./conanbuildinfo.props ../conanbuildinfo.props 

8. Visual Studio 2019でboostを含んだプロジェクト(himekuri2_win)をビルドする。
```

※ [visual studio 2019 extension conan](https://marketplace.visualstudio.com/items?itemName=conan-io.conan-vs-extension)

#### 必要に応じて実行する

```markdown
conan remove --locks
```