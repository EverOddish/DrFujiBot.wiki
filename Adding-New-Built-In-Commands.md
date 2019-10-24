# How to add a new built-in command

1. Open a command prompt or terminal and navigate to the DrFujiBot_Django directory.

2. Create an empty migration.

    `python3 manage.py makemigrations --empty dashboard`

3. Rename your empty migration file to something appropriate. Make sure to keep the same number at the start of the file name, and choose a name that describes the new command.

    `mv dashboard/migrations/0012_auto_20191024_1341.py dashboard/migrations/0012_example_command.py`

4. Open the new migration file in your favourite text editor or IDE. Add an operation to the list of operations as follows:

~~~~
    operations = [
        migrations.RunPython(create_example_command),
    ]
~~~~

5. Above the class definition but after the imports, add a new import for the default permission, and define the `create_example_command()` function as follows:

~~~~
from dashboard.models import DISABLED

def create_example_command(apps, schema_editor):
    Command = apps.get_model('dashboard', 'Command')

    cmd = Command(command='!example', permissions=DISABLED, is_built_in=True, cooldown=False, output=None)
    cmd.save()

class Migration(migrations.Migration):
~~~~

What this function is doing is retrieving the Command model, creating a new instance with the specified parameters, and then saving the new instance to the database. This code will be run every time a database is created from scratch, as well as any time an existing database is updated (**migrating** an old database to a new version).

6. Test the new command by running the migration:

    `python3 manage.py migrate`

You should see the following output:

~~~~
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, dashboard, sessions, westwood
Running migrations:
  Applying dashboard.0012_example_command... OK
~~~~

7. Implement a handler for the new command in either `DrFujiBot_Django/dashboard/lookup_commands.py` or `DrFujiBot_Django/dashboard/admin_commands.py`. Generally anything that uses Westwood will be in `lookup_commands.py` and everything else in `admin_commands.py`.

Add a new line in the `usage` dictionary:

~~~~
usage = {'!setgame': 'Usage: !setgame <pokemon game name>',
             ...
         '!example': 'Usage: !example <argument>',
}
~~~~

Add a new line in the `expected_args` dictionary corresponding to how many arguments are expected:

~~~~
expected_args = {'!setgame': 1,
                 ...
                 '!example': 1,
}
~~~~

Add a new line in the `handlers` dictionary:

~~~~
handlers = {'!setgame': handle_setgame,
            ...
            '!example': handle_example,
}
~~~~

Implement the handler:

~~~~
def handle_example(args):
    output = ''
    arg1 = args[0]
    ...
    return output
~~~~

Whatever string or list of strings is returned from the handler will be output by the bot.