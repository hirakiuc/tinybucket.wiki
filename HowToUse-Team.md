Hot to use Team.

# Team

```ruby
team = bucket.repo('team_name')

# just call `load` method if you need more attributes
team.load
```

### members

```ruby
members = team.members
```

### followers

```ruby
followers = team.followers
```

### following

```ruby
followings = team.following
```

### repos

```ruby
list = team.repos
```

### projects

```ruby
projects = team.projects
```

### project

```ruby
project = team.project(project_key)
```