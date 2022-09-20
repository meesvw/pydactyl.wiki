# User endpoints
## get_users
Usage:
```python
response = app.get_users()
```

## get_user
Usage:
```python
response = app.get_user()
```

## get_users_external
Usage:
```python
response = app.get_users_external()
```

## update_user
Usage:
```python
response = app.update_user()
```

Passable arguments:
```text
- user_id     :int    (required)
- email       :string
- username    :string
- first_name  :string
- last_name   :string
- admin       :bool
- password    :string
```

Example:
```python
# Updating user email and password
response = app.update_user(
               user_id=4,
               email="example2@mail.com",
               password="StrongPassword2"
           )
```

## delete_user
Usage:
```python
response = app.delete_user()
```

## create_user
Usage:
```python
response = app.create_user()
```

Passable arguments:
```text
- email       :string (required)
- username    :string (required)
- first_name  :string (required)
- last_name   :string (required)
- admin       :bool
- password    :string
```

Example:
```python
# Creating an admin user
response = app.create_user(
               email="example@mail.com",
               username="user",
               first_name="Steve",
               last_name="Harrington",
               admin=True,
               password="StrongPassword"
           )
```

**IMPORTANT** If you don't have a mail server the user will have to manually get a password.

# Node endpoints
## get_nodes
Usage:
```python
response = app.get_nodes()
```

## get_node_configuration
Usage:
```python
response = app.get_node_configuration()
```

## create_node
Usage:
```python
response = app.create_node()
```

## update_node
Usage:
```python
response = app.update_node()
```

## delete_node
Usage:
```python
response = app.delete_node()
```

## get_node_allocations
Usage:
```python
response = app.get_node_allocations()
```

# Location endpoints
## get_locations
Usage:
```python
response = app.get_locations()
```

## get_location
Usage:
```python
response = app.get_location()
```

## create_location
Usage:
```python
response = app.create_location()
```

## update_location
Usage:
```python
response = app.update_location()
```

## delete_location
Usage:
```python
response = app.delete_location()
```

# Database endpoints
## get_server_databases
Usage:
```python
response = app.get_server_databases()
```

## get_server_database
Usage:
```python
response = app.get_server_database()
```

## create_server_database (not finished)
Usage:
```python
response = app.create_server_database()
```

## reset_server_database
Usage:
```python
response = app.reset_server_database()
```

## delete_server_database
Usage:
```python
response = app.delete_server_database()
```

# Server endpoints
## get_servers
Usage:
```python
response = app.get_servers()
```

## get_server
Usage:
```python
response = app.get_server()
```

## get_server_details (not finished)
Usage:
```python
response = app.get_server_details()
```

## update_server_build (not finished)
Usage:
```python
response = app.update_server_build()
```

## create_server (not finished)
Usage:
```python
response = app.create_server()
```

## suspend_server
Usage:
```python
response = app.suspend_server()
```

## unsuspend_server
Usage:
```python
response = app.unsuspend_server()
```

## reinstall_server
Usage:
```python
response = app.reinstall_server()
```

## delete_server
Usage:
```python
response = app.delete_server()
```

## force_delete_server
Usage:
```python
response = app.force_delete_server()
```

# Nest endpoints
## get_nests
Usage:
```python
response = app.get_nests()
```

## get_nest
Usage:
```python
response = app.get_nest()
```

## get_nest_eggs
Usage:
```python
response = app.get_nest_eggs()
```

## get_nest_egg
Usage:
```python
response = app.get_nest_egg()
```
