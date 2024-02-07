Welcome to the renren-fast-vue wiki!

# 运行环境

![image](https://github.com/atguigu-gulimall/renren-fast-vue/assets/25660034/53b254ac-d960-4800-860a-38b44cdf163c)

# 问题解决

![image](https://github.com/atguigu-gulimall/renren-fast-vue/assets/25660034/9a71167d-752a-4c10-85ef-4b5320dc4c08)


1. 当我们使用 node 进行项目开发时，我们会使用 npm init 命令生成我们项目的骨架。
2. 如果我们想要在项目中引入某个 js 包，那么我们可以使用 npm install pakcagename，npm 会自动把依赖信息放入项目根目录下的 package.json 中，同时会把 js 包下载到 node_module 中；
3. 由于 js 包的版本命名规范限制和我们使用 js 包时写的版本号，导致今天使用的版本可 abc，到了明天下载下来的版本可能就变了；因此，node 给我们引入 packag-lock.json 文件，用来锁定当前项目所依赖的 js 包的版本，这样就保证了版本的一致性；
4. package-lock.json 文件存在后，npm 执行 install 命令后会首先根据这个文件来下载所需要的依赖包，因此如果修改了 package.json 文件中的版本信息，再次运行项目时就会出现版本冲突的问题，解决思路有两个：
  a. 重新生成 package-lock.json 文件；
  b. 【已验证，推荐使用这种方式】直接修改 package-lock.json 文件中的版本号；






