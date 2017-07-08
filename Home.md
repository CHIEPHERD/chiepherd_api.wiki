# Routing Keys

## overview

#### Projects
- [chiepherd.project.create](#1)
- [chiepherd.project.update](#2)
- [chiepherd.project.show](#3)
- [chiepherd.project.tasks](#4)
- [chiepherd.project.list](#5)
- [chiepherd.project.users](#users)

#### Tasks
- [chiepherd.task.create](#6)
- [chiepherd.task.update](#7)
- [chiepherd.task.show](#8)
- [chiepherd.task.delete](#9)

#### Users
- [chiepherd.user.update](#10)
- [chiepherd.user.show](#11)
- [chiepherd.user.list](#12)
- [chiepherd.user.activate](#13)
- [chiepherd.user.reset_password](#14)

#### Project Assignments
- [chiepherd.project.users](#15)
- [chiepherd.user.projects](#16)
- [chiepherd.project_assignment.create](#17)
- [chiepherd.project_assignment.update](#18)
- [chiepherd.project_assignment.delete](#19)

#### Task Assignments
- [chiepherd.task_assignment.create](#20)
- [chiepherd.task_assignment.delete](#21)
- [chiepherd.task.users](#22)
- [chiepherd.user.tasks](#23)

## Doc
### <a name="1">chiepherd.project.create</a>
Create a project and add a user to it as a Lead.
```yaml
{
  name: 'Chiepherd'
  label: 'project'
  description: '...description...'
  email: 'email@test.fr'
}
```

### <a name="2">chiepherd.project.update</a>
Update a project 
```yaml
{
  uuid: ''
  name: 'Chiepherd'
  label: 'projects'
  description: '...Awesome description...'
  visibility: true
}
```

### <a name="3">chiepherd.project.show</a>
send the specificity of a project 
```yaml
{
  uuid: '..an uid'
}
```

### <a name="users">chiepherd.project.users</a>
send all the user of the project 
```yaml
{
  uuid: '..an uid'
}
```

### <a name="4">chiepherd.project.tasks</a>
send all the tasks of the project 
```yaml
{
  uuid: '..an uid'
}
```

### <a name="5">chiepherd.project.list</a>
list all projects
```no payload```

### <a name="6">chiepherd.task.create</a>
create a task inside the project
```yaml
{
  projectUuid: ''
  ancestorUuid: ''
  title: 'Write some data'
  description: '...description...'
  type: 'Task'
}
```

### <a name="7">chiepherd.task.update</a>
update a task inside the project
```yaml
{
  uuid: ''
  ancestorUuid: ''
  title: 'Write some data'
  description: '...Awesome description...'
  type: 'Task'
}
```
### <a name="8">chiepherd.task.show</a>
update a task inside the project
```yaml
{
  uuid: ''
  ancestorUuid: ''
  title: 'Write some data'
  description: '...Awesome description...'
  type: 'Task'
}
```

### <a name="9">chiepherd.task.delete</a>
Delete a task inside the project
```yaml
{
  uuid: ''
}
```

### <a name="10">chiepherd.user.update</a>
```yaml
{
  email: 'email@test.fr'
  firstname: 'Emma'
  lastname: 'Swann'
  nickname: 'The Savior'
  description: '...description...'
}
```
### <a name="11">chiepherd.user.show</a>
show details of user
```yaml
{
  email: 'email@test.fr'
}
```

### <a name="12">chiepherd.user.list</a>
List all users
```no payload```

### <a name="13">chiepherd.user.activate</a>
Activate account of user
```yaml
{
  email: 'email@test.fr'
  active: false
}
```

### <a name="14">chiepherd.user.reset_password</a>
reset password of user
```yaml
{
  email: 'email@test.fr'
  password: ''
  passwordConfirmation: ''
}
```

### <a name="15">chiepherd.project.users</a>
get all users of a project
```yaml
{
  uuid: '88bf5a0e-5f72-403c-8ae0-51258ea14ab8'
}
```

### <a name="16">chiepherd.user.projects</a>
get all projects of user
```yaml
{
  email: 'email@test.fr'
}
```

### <a name="task">chiepherd.user.tasks</a>
get all task of the project of an user
```yaml
{
  email: 'email@test.fr'
  projectUuid: ''
}
```

### <a name="17">chiepherd.project_assignment.create</a>
create an assignment to a project
```yaml
{
  email: 'email@test.fr'
  projectUuid: ''
  rank: 'Dev'
}
```

### <a name="18">chiepherd.project_assignment.update</a>
update the assignment
```yaml
{
  email: 'email@test.fr'
  projectUuid: ''
  rank: ''
}
```

### <a name="19">chiepherd.project_assignment.delete</a>
delete the assignment
```yaml
{
 uuid: ''
}
```

### <a name="20">chiepherd.task_assignment.create</a>
Assign a task to an user
```yaml
{
  userUuid: ''
  taskUuid: ''
}
```

### <a name="21">chiepherd.task_assignment.delete</a>
remove a task to an user
```yaml
{
  userUuid: ''
  taskUuid: ''
}
```

### <a name="22">chiepherd.task.users</a>
get all users assigned to the task
```yaml
{
  uuid: ''
}
```

### <a name="23">chiepherd.users.tasks</a>
get all tasks assigned to an users
```yaml
{
  uuid: ''
}
```