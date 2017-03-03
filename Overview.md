# superg



```
# config/datatypes.yml

username:
  base_type: :string
  string_validations: only_printable_characters, asdf_asdf_asdf, asdf_asdf_asdf

password_digest:
  base_type: :string
  string_validations: only_printable_characters, asdf_asdf_asdf, asdf_asdf_asdf
  pre-hook, etc

email:
  base_type: string
  string_validations: email_format

markdown:
  base_type: text
  string_validations: only_printable_characters_and_newlines

image:
  base_type: string
  uploader: ImageUploader

url:
  base_type: string
  string_validations: 

zip_file:
  base_type: string
  string_validations: only_printable_characters, starts_with_non_whitespace, ends_with_non_whitespace
  uploader: ZipFileUploader

slug:
  base_type: string
  string_validations: only_printable_characters, starts_with_non_whitespace, ends_with_non_whitespace
  auto_generated: true
  unique: true  
```



```
# config/models.yml

User:
  username:
    datatype: username
    unique: true
  slug: slug
  password: password
  email: email
  description: markdown
  has_and_belongs_to_many: games

Game:
  title: title
  slug: slug
  description: markdown
  has_and_belongs_to_many: users
  has_many: game_files

GameFile:
  file: zip_file
  label: title
  description: markdown
  belongs_to: game

```



```
# initializers/superg.rb

Superg.config do |config|
  config.vcs = :git
end

```





- check for custom datatypes in models.yml
- validate format, logic of models.yml
- ensure datatypes.yml is present
- ensure datatypes.yml contains listed formats
- ensure association validator helper func is present
- ensure validators/string_format_validator.rb is present (should be in gem, actually)

### Some Psudocode for the process:

```
for each model:
{
  # Create db migration for Xxxx (do not include associations)
  # Migrate and save udpated schema
  # add empty model Xxxx file in app/models/xxxx.rb (with no associations)
  # ensure presence of test/models/Xxxx_test.rb (if needed)
  # add validations on model, and tests (not on associations, tho)
}

for each shared has_and_belongs_to_many association:
{
  # Create join table db migration (if necessary)
  # run db migration
  # ensure presence of test/models/xxxx_test.rb (if needed)
  # add relation to both models, add test validation to both models
}

for each association:
{
  # Create db migration (if necessary)
  # Migrate and save udpated schema  (if necessary)
  # add association to model app/models/Xxxx.rb (with no associations)
  # ensure presence of test/models/Xxxx_test.rb (if needed)
  # add association validations on model, and tests
}
```