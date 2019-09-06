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
        sudo -u postgres createuser --interactive (Enter No for the subsequent questions after the name and password).
        sudo -u postgres createdb --owner <user_you_created_above> <db_name>

### Configuration

* Setup airflow configuration

        echo AIRFLOW_HOME=../airflow > .env
        pipenv shell
        airflow initdb

* Update configuration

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