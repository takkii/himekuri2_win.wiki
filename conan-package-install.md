### visual studio env

```markdown
# 環境構築後
1. ※ Visual Studio 2019 拡張機能 conan install

2. git clone git@github.com:takkii/himekuri2_win.git

3. cd GitHub/himekuri2_win/himekuri2_win

4. mkdir build && cd build

# visual studio 2019

5. pip3 install conan

6. conan install ..

# visual studio 2022

5. pip3 install conan

6. conan install .

7. conan remove boost

※ 1.73.0を消す

# 共通

8. cp ./conanbuildinfo.props ../conanbuildinfo.props 

9. Visual Studioでboostを含んだプロジェクト(himekuri2_win)をビルドする。
```

※ [visual studio 2019 extension conan](https://marketplace.visualstudio.com/items?itemName=conan-io.conan-vs-extension)

#### 必要に応じて実行する

```markdown
conan remove --locks
```