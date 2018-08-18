Welcome to the Devel.ch wiki!

Windowsでファイル共有

```
config.vm.provider "virtualbox" do |vb|
    vb.customize ["setextradata", :id, "VBoxInternal2/SharedFoldersEnableSymlinksCreate/共有フォルダ名", "1"]
end
```

管理者権限で`vagrant up`する