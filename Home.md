Welcome to the rails6-multidbsupp-connectionswitching wiki!

Take care of env settings

`config.active_record.database_selector = { delay: 2.seconds }`
`config.active_record.database_resolver = ActiveRecord::Middleware::DatabaseSelector::Resolver`
`config.active_record.database_resolver_context = ActiveRecord::Middleware::DatabaseSelector::Resolver::Session`