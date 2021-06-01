### Faker and FactoryBot Help
```rb
# Use this in all your tests to make testing easier
# Create a file in `factories` directory with the plural name of the model. For Post it would be `posts.rb`

# This definition goes in the file mentioned above
FactoryBot.define do
  factory :model_name do
    attr_1_here { Faker::Name.name }
    attr_2_here { Faker::Address.street }
  end
end

# Usage in tests, these will create a record in the database of the model with random data using Faker
test_model = FactoryBot.create(:model_name)
child_model = FactoryBot.create(:another_model_name, parent_model_name: test_model)

```
[Additional Resources on FactoryBot](https://github.com/thoughtbot/factory_bot_rails)

[Faker Resource](https://github.com/faker-ruby/faker)