这是一个简单的安装指南

# 在Linux主机上安装
假设你已经安装好了 MongoDB 和 Redis 服务 并且分别运行在 localhost:27017 和 localhost:6379

## 从源代码安装
<div class="highlight highlight-source-shell"><pre>
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash    // Install nvm from 
cd Hello
<a href="locahost">HI</a>
</pre></div>

```bash
yum install git -y 
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash    // Install nvm from https://github.com/creationix/nvm
nvm install node
nvm use node
git clone https://github.com/Indexyz/Identity.git  
cd Identity 
nano Config.js                                                                         // Edit your settings
npm install 
npm run start                                                                          // visit your localhost:3000
```

## 从Docker上运行
有提供一个自动构建的Docker Repo在[Docker Hub](https://hub.docker.com/r/indexyz/identity/)

可以使用以下命令来运行
```bash
docker run -d --name identity \
    -p 8080:3000 -e ENV=ENV \             //Found env in https://github.com/Indexyz/Identity/wiki/Environment
    indexyz/identity
```