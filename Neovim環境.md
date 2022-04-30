# Neovim用Perl環境の準備

``` shell
# cpanm をインストール
cpan App::cpanminus
# terminalを再起動すると、cpanmが利用可能に

# cpanm から Neovim::Ext を導入 
cpanm Neovim::Ext
# IO::Async で失敗 → --force でインストール
```