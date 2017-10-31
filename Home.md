#attributes encrypted 3.0.3 (with active record)

In your model add

```rb
class User < ApplicationRecord
  attribute :ssn # will throw a deprecation warning if missing
  attr_encrypted :ssn, key: "enter a key that is exactly 32 charcters"
end
```

add columns to database table

```rb
class AddEncryptedColumnsToUsers < ActiveRecord::Migration[5.1]
  def change
  	add_column :users, :encrypted_ssn, :string
  	add_column :users, :encrypted_ssn_iv, :string
  end
end
```

#usage

```rb
  user = User.new
  user.ssn = '123-45-6789'
  user.ssn # returns the unencrypted object ie. '123-45-6789'
  user.encrypted_ssn # returns the encrypted version of :ssn
  user.save
```

To enable the ability to query(ex: `User.find_by_ssn("123-45-6789")`), you need to revert back to the deprecated method

Change your model to:

```rb
class User < ApplicationRecord
  attribute :ssn # will throw a deprecation warning if missing
  
  #use deprecated mode for query ability
  attr_encrypted :ssn, key: "enter a key that is exactly 32 charcters", algorithm: 'aes-256-cbc', mode: :single_iv_and_salt, insecure_mode: true
end
```

