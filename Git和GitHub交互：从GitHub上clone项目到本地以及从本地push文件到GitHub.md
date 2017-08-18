## 如何从GitHub上clone项目到本地？

* 第一步，在本地创建一个文件夹，有两种方法。第一种是在终端上输入 mkdir <文件夹名称> //<>表示文件名；第二种方式是直接在某个目录下新建一个文件夹，例如，mkdir test
* 第二步，cd 进入我创建的文件夹，例如，cd test //test 就是我创建的一个文件夹
* 第三步，clone <URL> //copy一个我想要clone的项目地址；回车一下，就可以看到clone的信息。例如，clone https://github.com/spockwu/test.git
clone成功后，就会在文件夹里显示出我克隆的项目 spockwu/test
****但是。。。****

我们肯定会遇到要修改文件夹，那么如何保证你修改过后的内容会同步到GitHub上呢？

例如，我添加了6张图片到这个test文件夹，如何查看我的文件是否改动过了呢？
1. cd test
1. git status

// 通过git status执行后，在终端会显示你改了多少文件，改动的代码会显示为红色。（改动包涵：增加文件、删除文件、修改文件）
在提交是发现改了别人的文件怎么办？
先删除那个被修改的文件。
rm chenjun.json
再重新拉一份新的
git checkout chengjun.json
然后继续你的git操作。
//copy自 [https://github.com/xugy0926/getting-started-with-javascript/issues/150](https://github.com/xugy0926/getting-started-with-javascript/issues/150)

## 如何把本地文件push到GitHub上？

1. git add -A //A 大写，约定俗成吗？
//添加修改到本地仓库的缓存区域
1. git commit -m "some pictures"
//把缓存区域的修改提交到本地仓库
3. git push origin master
//将本地仓库的提交推送到到远程仓库

## 在GitHub上新建一个项目（略）
