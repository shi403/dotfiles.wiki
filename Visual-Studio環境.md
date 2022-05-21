[VsVimの設定](https://inaenomaki.hatenablog.com/entry/2018/12/24/163016)

C-[
  
C-[で[ノーマルモード](http://d.hatena.ne.jp/keyword/%A5%CE%A1%BC%A5%DE%A5%EB%A5%E2%A1%BC%A5%C9)に戻れるようにする  

[ツール]->[オプション]を開く  
[環境]->[キーボード]を開く  
「以下の文字列を含むコマンドを表示」の欄に 「編集.選択解除」といれて、下の一覧に出てきた「編集.選択解除」を選ぶ  
「ショートカットキー」の枠内で「C-[」を押す  
割り当てボタンを押す  
参考 : [VsVimのC-[を使えるようにする](https://qiita.com/ssashir06/items/f0e333719ee4fc12b2c6)  

[vsvimrcサンプル](https://wonwon-eater.com/vsvim-install/)
``` vim
" vsvimrc
set number
set hlsearch
set ignorecase
set smartcase
"leaderキーを変更
let mapleader = "<Space>"
#Insert Mode
inoremap jk <ESC>
"Normal Mode
"clear hightlight
nnoremap <Leader>/ :noh<CR>
nnoremap <Leader>w :vsc ファイル.選択されたファイルを上書き保存<CR>
nnoremap <Leader>e :vsc 表示.ソリューションエクスプローラー<CR>
nnoremap <Leader>p :vsc 編集.ファイルに移動<CR>
nnoremap <Leader>t :vsc 編集.シンボルに移動<CR>
nnoremap <Leader>o :vsc 編集.メンバーに移動<CR>
nnoremap gf :vsc 編集.すべての参照を検索<CR>
nnoremap gD :vsc 編集.宣言へ移動<CR>
nnoremap <C-w><C-o> :vsc ファイル.このウィンドウ以外すべて閉じる<CR>
"次のタブへ
nnoremap <C-l> gt
"前のタブへ
nnoremap <C-h> gT
"5行上へ
nnoremap K 5k
"5行下へ
nnoremap J 5j
"末尾の改行を削除後に結合
nnoremap <Leader>j J
#Visual Mode
vnoremap K 5k
vnoremap J 5j
```