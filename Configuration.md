# Configuring Broadside
It is recommended for you to wrap your configurations in a block like so:

```ruby
Broadside.configure do |config|
  ...
end
```

By default, the CLI will assume the existence of a `config/broadside.conf.rb` file in your application root directory. You may optionally place a `~/.broadside/config.rb` global configuration file in your home directory. The global configuration will be used as a fallback, which is useful for defining `ssh` configs or other defaults that a specific application would not want to check in.

## List of Configurations
#### base.application
Name of your application.

#### base.docker_image
Docker image that your application uses.

#### base.logger

#### base.prehook
See section on [hooks](#hooks)

#### base.posthook
See section on [hooks](#hooks)

#### aws.region
AWS region that your infrastructure is hosted on.

#### aws.credentials

#### deploy.type
Currently only supports `'ecs'`.

#### deploy.ssh
SSH configurations to access instances in your cluster. Expects format:

```ruby
TARGET_NAME: {
  user: 'ssh_user',
  keyfile: 'path_to_keyfile',
  proxy: { # optionally specify a proxy host
    host: 'proxy_host',
    port: 'proxy_port'
  }
}
```

#### deploy.tag
Default tag to use for deployments.

#### deploy.rollback
Default number of releases to rollback on failure

#### deploy.timeout
Number of seconds given for deployment until considered a failure.

#### deploy.target
Default deploy target to use.
#### deploy.targets
Your deploy targets. Expects format:

```ruby
{
  scale: NUM,
  env_file: 'path_relative_to_conf_file_or_absolute_path',
  command: 'optional_command_to_pass_into_application_container',
  predeploy_commands: [
    'first_predeploy_command',
    ...
  ]
}
```

#### deploy.scale
Default scale used if not specified in deploy targets.

#### deploy.env_vars
Key-value mapping of environment variables to inject in to the docker container. Normally loaded through an `env_file` specified in the deploy target.

#### deploy.command
Default command to use if not specified in the deploy target.

#### deploy.predeploy_commands
List of default commands to run in an instance of the application prior to performing the deploy.

#### deploy.bootstrap_commands
List of commands to run when bootstrapping a new instance of the application.

#### deploy.instance

#### ecs.cluster
Name of ECS cluster for where to deploy the application

#### ecs.poll_frequency
Number of seconds in between polling ECS for deployment status updates.

# Hooks
- You can define your own prehooks and posthooks if you are using broadside from the command line.
- This can be useful if you need to perform some prerequisite actions or cleanup tasks.
- In your `broadside.conf.rb`, add the following:

  ```ruby
  # optionally require external code, if you don't want logic in the configuration file
  require_relative '../deploy_prereqs'

  Broadside.configure do |config|
    config.base.prehook = proc do |param| # also supports config.base.posthook
      if param[:command] == :deploy && param[:subcommand] == :short
        DeployPrereqs.do_something
      else
      # ...
      end
    end
  end
  ```

- The prehook will be called immediately after command line arguments are parsed, and the posthook after a command runs successfully. Note that the posthook does not get called if there is an error during execution.
- If your hook needs access to the configuration, you may use `Broadside.config` to grab this object.
