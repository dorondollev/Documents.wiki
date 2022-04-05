> First look how it was in the beginning

`# cat /etc/project`

`system:0::::`

`user.root:1::::`

`noproject:2::::`

`default:3::::`

`group.staff:10::::`

`user.oracle:100::oracle::project.max-shm-memory=(priv,12884901888,deny)`
> Mistakenly I've replaced earlier configuration

`# projmod -K "project.max-shm-ids=(privileged,512,deny)" user.oracle`
> And the result of that was:

`# cat /etc/project`

`system:0::::`

`user.root:1::::`

`noproject:2::::`

`default:3::::`

`group.staff:10::::`

`user.oracle:100::oracle::project.max-shm-ids=(privileged,512,deny)`

> So, I changed it again

`# projmod -sK "project.max-shm-memory=(priv,12884901888,deny)" user.oracle`

`# cat /etc/project`

`system:0::::`

`user.root:1::::`

`noproject:2::::`

`default:3::::`

`group.staff:10::::`

`user.oracle:100::oracle::project.max-shm-ids=(privileged,512,deny);project.max-shm-memory=(priv,12884901888,deny)`