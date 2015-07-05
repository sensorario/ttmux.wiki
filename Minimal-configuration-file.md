    declare -A window_list=()

    branch='master'
    session_name='Vagrant'

    window_list+=([workspace]="vim ttmux.ttmux")
    window_list+=([varwww]="cd /var/www")
    window_list+=([readme]="vim README.md")

    ordered_windows=(
        workspace
        varwww
        readme
    )