Welcome to the ZoberWeb wiki!

To run locally:

rake db:[create,migrate,seed]

rake import:categories

rake import:filters

npm install

figaro install

add to application.yml -
'''
development:
    google_maps_api_key: << whatever the key is >>
'''

rails s