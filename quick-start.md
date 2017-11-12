Установка
---------

Пока поддерживается установка только в качестве подмодуля.
Для одного шаблона
```bash
$ cd ~/path/to/project/document_root
$ git submodule add https://github.com/pr0n1x/qubiti.git local/templates/.qubiti
$ cd local/templates/.qubiti
$ git checkout master
$ git pull
$ npm install --production
```

Переходим в папку шаблона сайта и устанавливаем gulpfile.js
```
$ cd ~/path/to/poject/document_root/local/templates/site_teplate_name/
$ cp ../.qubiti/install.gulpfile.js ../site_teplate_name/gulpfile.js
$ # Устанавливаем instance gulp-а для шаблона сайта Битрикс.
$ npm install gulp --save
```


