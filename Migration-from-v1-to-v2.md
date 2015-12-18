# Command differences

Description | v1 | v2 | Remarks
--- | --- | --- | ---
Login into API | `:Gista --login` | `:Gista login` | v2 supports multi-account and multi-API
Logout from API | `:Gista --logout` | `:Gista logout` | v2 supports multi-API
Open a gist | `:Gista --open` | `:Gista open` | v2 supports temporary authorized session
Post a gist | `:Gista --post` | `:Gista post` | v2 supports non current buffers/files posting
Patch a gist | `:Gista --post` | `:Gista patch` | v2 use a different command for patching
List gists | `:Gista --list` | `:Gista list` | v2 does not request gists automatically

WIP.