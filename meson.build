project('videohelper', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0',
  default_options: [
    'warning_level=2',
    'c_std=gnu11',
  ],
)

# Dependencies
gtk_dep = dependency('gtk4', version: '>= 4.0')

# Application ID
app_id = 'com.github.strawberrylam.VideoHelper'

# Configuration data
conf_data = configuration_data()
conf_data.set_quoted('APP_ID', app_id)
conf_data.set_quoted('VERSION', meson.project_version())

configure_file(
  output: 'config.h',
  configuration: conf_data,
)

# Include directories
config_h_inc = include_directories('.')

# Subdirectories
subdir('data')
subdir('src')
