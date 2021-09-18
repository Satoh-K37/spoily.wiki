#Composeファイルのバージョン。公式サイトの最新バージョン
version: '3.8'

volumes:
  mysql-volume:

services:
  # アプリケーションサーバーなのでappにする。PHPが動く。
  app:
    build:
      context: .
      dockerfile: ./docker/php/Dockerfile
    volumes:
      - ./src/:/var/www/html
    # 環境変数を設定
    environment:
      - DB_CONNECTION=mysql
      - DB_HOST=db
      - DB_PORT=3306
      - DB_DATABASE=${DB_NAME}
      - DB_USERNAME=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}

#ngixコンテナの設定。WebサーバーなのでWebにする
  web:
    build:
      # ビルドするDockerfileの指定
      context: .
      dockerfile: ./docker/nginx/Dockerfile
    # ローカル（お使いのPC）とDockerコンテナ間のポート番号の対応付けを設定
    ports:
      - ${WEB_PORT}:80
    # コンテナ間の依存関係を設定するオプション
    depends_on:
      - app
    # ローカルとDockerコンテナ間のディレクトリ・ファイル等のリソースを対応つける設定するオプション
    volumes:
      - ./src/:/var/www/html
# ngixコンテナの設定ここまで

# DBサーバーの設定。MySQLが動く
  db:
    build:
      context: .
      dockerfile: ./docker/mysql/Dockerfile
    ports:
      - ${DB_PORT}:3306
    environment:
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      TZ: 'Asia/Tokyo'
    # データを永続的に保存する場所を指定
    volumes:
      - mysql-volume:/var/lib/mysql