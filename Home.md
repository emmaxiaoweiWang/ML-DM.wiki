Welcome to the ML-DM wiki!

# python 
        def date_get(x):
        date_time = x.split(":")[0]
        return date_time

    team_mape['date'] = team_mape['gmt_modified'].apply(date_get)


