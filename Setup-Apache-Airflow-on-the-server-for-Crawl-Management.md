### System Specs

* Minimum 4GB RAM.
* Ubuntu >=16.04 (the distribution should have systemd to follow the process below).

### Installation

* Update system and install basic dependencies.

        sudo apt-get update
        sudo apt-get install python3-dev python3-pip
        sudo pip install pipenv

* Setup the env.

        git clone https://github.com/CivicDataLab/hp-fiscal-data-explorer.git
        cd hp-fiscal-data-explorer/scraper
        pipenv install --ignore-pipfile --three

* Install postgresql and create a db

        sudo apt-get install postgresql postgresql-contrib
        sudo systemctl start postgresql
        sudo -u postgres createuser --interactive -P (Enter No for the subsequent questions after the name and password).
        sudo -u postgres createdb --owner <user_you_created_above> <db_name>

### Configuration

* Setup airflow configuration

        cd scraper
        echo AIRFLOW_HOME=../airflow > .env
        pipenv shell
        airflow initdb

* Update configuration in `/path/to/hp-fiscal-data-explorer/airflow/airflow.cfg`.

        dags_folder = /path/to/hp-fiscal-data-explorer/scheduler/tasks
        base_log_folder = /path/to/hp-fiscal-data-explorer/scheduler/logs
        dag_processor_manager_log_location = /path/to/hp-fiscal-data-explorer/scheduler/logs/dag_processor_manager/dag_processor_manager.log
        plugins_folder = /path/to/hp-fiscal-data-explorer/scheduler/plugins
        child_process_log_directory = /path/to/hp-fiscal-data-explorer/scheduler/logs/scheduler
        sql_alchemy_conn = postgresql://<username>:<password>@localhost/<db_name>
        executor = LocalExecutor
        load_examples = False
        
        [webserver]
        authenticate = True
        auth_backend = airflow.contrib.auth.backends.password_auth

* Make the config update take effect

        airflow initdb (it will now use the postgres db to create tables, you can safely delete the `airflow.db` sqlite file).

* Create an admin user to log in (from the [docs](https://airflow.apache.org/security.html#password))

        $ cd /path/to/hp-fiscal-data-explorer/airflow
        $ python
        Python 2.7.9 (default, Feb 10 2015, 03:28:08)
        Type "help", "copyright", "credits" or "license" for more information.
        >>> import airflow
        >>> from airflow import models, settings
        >>> from airflow.contrib.auth.backends.password_auth import PasswordUser
        >>> user = PasswordUser(models.User())
        >>> user.username = 'new_user_name'
        >>> user.email = 'new_user_email@example.com'
        >>> user.password = 'set_the_password'
        >>> session = settings.Session()
        >>> session.add(user)
        >>> session.commit()
        >>> session.close()
        >>> exit()

* Launch the server and scheduler

        airflow webserver -p 8080
        airflow scheduler

You can now navigate to `localhost:8080` and see the airflow dashboard.
To run the DAGs that you have already created, just toggle the DAG switch to `On` and it will start scheduling the tasks.

### Run Airflow with systemd

Ref: [Running Airflow with systemd](https://airflow.apache.org/howto/run-with-systemd.html#running-airflow-with-systemd)

* Create a `service unit` for webserver in `/etc/systemd/system` with the name `airflow-webserver.service` and put following content:

        [Unit]
        Description=Airflow webserver daemon
        After=network.target postgresql.service mysql.service redis.service rabbitmq-server.service
        Wants=postgresql.service mysql.service redis.service rabbitmq-server.service

        [Service]
        Environment="PATH=/path/to/home/.local/share/virtualenvs/<venv_name>/bin/:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
        Environment="AIRFLOW_HOME=/path/to/hp-fiscal-data-explorer/airflow"
        User=<user>
        Group=<group>
        WorkingDirectory=/path/to/hp-fiscal-data-explorer/scraper
        Type=simple
        ExecStart=/usr/local/bin/pipenv run airflow webserver -p 8080
        Restart=on-failure
        RestartSec=5s
        PrivateTmp=true

        [Install]
        WantedBy=multi-user.target

* Create a `service unit` for scheduler in `/etc/systemd/system` with the name `airflow-scheduler.service` and put following content:

        [Unit]
        Description=Airflow scheduler daemon
        After=network.target postgresql.service mysql.service redis.service rabbitmq-server.service
        Wants=postgresql.service mysql.service redis.service rabbitmq-server.service

        [Service]
        Environment="PATH=/path/to/home/.local/share/virtualenvs/<venv_name>/bin/:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
        Environment="AIRFLOW_HOME=/path/to/hp-fiscal-data-explorer/airflow"
        User=<user>
        Group=<group>
        WorkingDirectory=/path/to/hp-fiscal-data-explorer/scraper
        Type=simple
        ExecStart=/usr/local/bin/pipenv run airflow scheduler
        Restart=always
        RestartSec=5s

        [Install]
        WantedBy=multi-user.target

* Enable both services

        sudo systemctl enable airflow-webserver.service
        sudo systemctl enable airflow-scheduler.service

* Start the services

        sudo systemctl start airflow-webserver.service
        sudo systemctl start airflow-scheduler.service

**NOTE**: Whenver you make changes to the `service units`, make sure to reload the systemd daemon by

    sudo systemctl daemon-reload

### Run Airflow behind a reverse proxy

Ref: [Running Airflow behind a reverse proxy](https://airflow.apache.org/howto/run-behind-proxy.html#running-airflow-behind-a-reverse-proxy)

* Create an nginx configuration for airflow in `/etc/nginx/sites-available/airflow` and put the following content:

        server {
          listen 80;
          server_name <server_name>;

          location /myorg/airflow/ {
              proxy_pass http://localhost:8080;
              proxy_set_header Host $host;
              proxy_redirect off;
              proxy_http_version 1.1;
              proxy_set_header Upgrade $http_upgrade;
              proxy_set_header Connection "upgrade";
           }
        }

* Check the configuration, it should return `OK`.

        sudo nginx -t

* Create a symlink for this

        sudo ln -s /etc/nginx/sites-available/airflow /etc/nginx/sites-enabled

* Restart nginx

        sudo systemctl restart nginx.service