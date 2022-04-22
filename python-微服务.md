 #### 常规开发
 1. 使用pre-commit和black进行代码格式管理
 2. 微服务的接口文档管理redoc，可以使用swagger_aggreator
 3. random 推荐使用 secrets安全版本(生成随机密钥、凭证等)
 4. python流程开发，可使用airflow(loonpflow)
 5. python包管理-pipenv
 6. python数据流处理框架：faust框架
 7. bugzila 缺陷管理系统使用
 8. 增量数据同步工具，可尝试：debedium
  `
  PostgreSQL->PostgreSQL的同步，目标库版本不低于源库版本，使用开源工具Pglogical
  PostgreSQL->非PostgreSQL的同步，或高版本PostgreSQL->低版本PostgreSQL，使用Debezium + Kafka + 自行开发消费端
  `
 9. 微服务：kong(api网关)+Linkerd(服务网格) 
 
 #### 微服务目录结构
 
```
├── config                                  # django配置文件，也被用于容器环境变量                
├── docker                                 # 本服务docker镜像构建文件
│   ├── ci.sh
│   ├── django                             # 本服务dockerfile及入口shell文件
│   └── docker-compose.staging.yaml        # 本服务docker-compose构建文件
├── docker-compose.override.yaml.example   # docker-compose overlay样例
├── docker-compose.yaml.example            # docker-compose 样例
├── docs                                   # 生成本服务文档
│   ├── conf.py
│   ├── documents
│   ├── index.rst
│   ├── make.bat
│   ├── Makefile
│   ├── pages
│   ├── README.rst
│   ├── requirements.txt
│   ├── _static
│   └── _templates
├── health_check_storage_test              # docker-compose health check reasult
├── helm                                   # helm部署相关文件
│   ├── auth                               # 本服务helm charts
│   ├── config                             # 服务构建时的配置文件，等同于上级目录config
│   └── kustomization.yaml                 # helm部署时用于生成configmap
├── __init__.py
├── istio                                  # mesh网格相关配置
│   └── auth.yaml.example
├── manage.py                              # django项目入口
├── poetry.lock                            # 依赖包锁定
├── pyproject.toml                         # 项目依赖包，poetry.lock由此生成
├── README.md
├── server                                 # 实际业务app
│   ├── apps
│   ├── extres                             # 其它服务api
│   ├── __init__.py
│   ├── __pycache__
│   ├── settings                           # 开发和生产配置文件
│   ├── urls.py                            # django路由
│   └── wsgi.py                            # wsgi app
├── setup.cfg
├── sql                                    # sql脚本
│   ├── create_database.sql
│   └── drop_database.sql
└── tests                                  # 测试相关
    ├── conftest.py
    ├── test_apps
    └── test_server
```
	