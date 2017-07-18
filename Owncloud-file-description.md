TODO: find owncloud file specification. Somewhere. Might just exist in source code

# Variables to set

$owncloud_data_root = wherever owncloud is putting files
$owncloud_user = the owncloud user under whom the published data resides
$departmental_publisher_folder = the folder name for published data in above mentioned user account

$project_specification_folder_structure = path to an a file as defined by the relevant wiki documentation. See links below to find relevant wiki documentation page for your project.

See [dldc wiki documentation page for campub accessioning specification](https://dldc.lib.uchicago.edu/dl/collections/campub-specs.html) for description of how mvol folders and files need to be arranged

See [dldc documentation page listing all specifications for digital collection file and folder arrangement for other collections](https://dldc.lib.uchicago.edu/dl/#sec-3-4)

The path will be constructed like the following example

$owncloud_data_root/$owncloud_user/$departmental_publishing_folder/$project_specification_folder_structure

