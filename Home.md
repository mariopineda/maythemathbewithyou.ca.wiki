Setting up correct locale on nix workstation (from https://gitlab.com/gitlab-com/support-forum/issues/2668) 

- apt-get install -y locales
  - echo "en_US UTF-8" > /etc/locale.gen
  - local-gen en_US.UTF-8
  - locale-gen en_US.UTF-8
  - export LANG=en_US.UTF-8
  - export LANGUAGE=en_US:en
  - export LC_ALL=en_US.UTF-8
