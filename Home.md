Welcome to the Devel.ch wiki!

Windowsでファイル共有

```
config.vm.provider "virtualbox" do |vb|
    vb.customize ["setextradata", :id, "VBoxInternal2/SharedFoldersEnableSymlinksCreate/共有フォルダ名", "1"]
end
```

管理者権限で`vagrant up`する

Homestead構築  
composer install  
npm install  
（yarnでも可）  
npm run build  
artisan generate:キー作るやる  
cp .env.example .env  