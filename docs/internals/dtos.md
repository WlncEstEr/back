# DTOs

## AuthDto
- email: string (email)
- password: string (min 6)
- name?: string
- phone?: string
- post?: Post (enum from Prisma)

## UserDto
- email?: string
- name?: string
- phone?: string
- post?: Post
- password?: string (min 6)

## CreateDocDto
- station_otpr: string
- station_nazn: string
- notpr: string
- npol: string
- way_code: string
- dat_oform: string
- dat_ceh_otpr: string
- dat_st_otpr: string
- dat_st_nazn: string
- dat_ceh_nazn: string
- usr_ceh_otpr: string
- usr_st_otpr: string
- usr_st_nazn: string
- usr_ceh_nazn: string
- user_id: string
- status: string

## UpdateDocDto
- All fields optional from `CreateDocDto` except `user_id`

## CreateWayDto
- way_code: string

## CreateCehDto
- kceh: number
- nceh?: string
- shceh?: string

## CreateTovarDto
- inside_load_code: number
- inside_load_name?: string

## CreateStationDto
- station_inside_code: number
- station_inside_name?: string

## CreateVagonDto
- nvag: number
- kodtvag?: string
- gpod?: string
- vesvag?: string
- ves_grotp?: string

## CreateVagnDto
- ndoc: string
- nvag: number
- inside_load_code: string
- kodtvag: string
- gpod: string
- vesvag: string
- ves_grotp: string
- ves_proves: string
- dat_ceh_otpr: string
- dat_st_otpr: string
- dat_st_nazn: string
- dat_ceh_nazn: string
- usr_ceh_otpr: string
- usr_st_otpr: string
- usr_st_nazn: string
- usr_ceh_nazn: string
- num_doc: number
