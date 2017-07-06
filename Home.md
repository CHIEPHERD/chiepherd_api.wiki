# Chiepherd API

## Routing Keys

### overview

#### Pojects
- [chiepherd.project.create](#1)
- [chiepherd.project.update](#2)
- [chiepherd.project.show](#3)
- [chiepherd.project.tasks](#4)
- [chiepherd.project.list](#5)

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

### Doc
#### <a name="1">chiepherd.project.create</a>
Create a project and add a user to this as a Lead.
```yaml
{
  name: 'Chiepherd'
  label: 'project'
  description: '...description...'
  email: 'email@test.fr'
}
```


#### <a name="2">chiepherd.project.update</a>
#### <a name="3">chiepherd.project.show</a>
#### <a name="4">chiepherd.project.tasks</a>
#### <a name="5">chiepherd.project.list</a>
#### <a name="6">chiepherd.task.create</a>
#### <a name="7">chiepherd.task.update</a>
#### <a name="8">chiepherd.task.show</a>
#### <a name="9">chiepherd.task.delete</a>
#### <a name="10">chiepherd.user.update</a>
#### <a name="11">chiepherd.user.show</a>
#### <a name="12">chiepherd.user.list</a>
#### <a name="13">chiepherd.user.activate</a>
#### <a name="14">chiepherd.user.reset_password</a>
#### <a name="15">chiepherd.project.users</a>
#### <a name="16">chiepherd.user.projects</a>
#### <a name="17">chiepherd.projec_assignmentt.create</a>
#### <a name="18">chiepherd.project_assignment.upadte</a>
#### <a name="19">chiepherd.project_assignment.delete</a>
#### <a name="20">chiepherd.task_assignment.create</a>
#### <a name="21">chiepherd.task_assignment.delete</a>
#### <a name="22">chiepherd.task.users</a>
#### <a name="23">chiepherd.users.tasks</a>