# Services

## AuthService
- login(dto: AuthDto) -> { user, docs, accessToken, refreshToken }
- register(dto: AuthDto) -> { user, accessToken, refreshToken }
- getNewTokens(refreshToken: string) -> { user, accessToken, refreshToken }
- addRefreshTokenToResponse(res, refreshToken)
- removeRefreshTokenFromResponse(res)

## UserService
- getAllUser() -> User[]
- getById(id) -> User
- lenghtUser() -> boolean
- getByEmail(email)
- getProfile(id) -> { user, docs }
- create(dto: AuthDto) -> User
- update(id, dto: UserDto) -> Partial<User>

## DocService
- getByNDOC(id: number)
- getLastNDOC() -> { ndoc }
- getAll() -> { docs }
- getDocForOneUser(id) -> TransDoc[]
- creacteDoc(dto: CreateDocDto) -> TransDoc
- deleteDoc(ndoc: string) -> TransDoc
- updateDoc(ndoc: string, dto: UpdateDocDto) -> TransDoc

## VagnService
- getById(ndoc: string) -> transStr[]
- getAll() -> transStr[]
- creacteVag(dto: CreateVagnDto)
- deleteVag(id: string)

## VagonsService
- getAll() -> intVagon[]
- createVagons(dto: CreateVagonDto) -> intVagon
- deleteTovar(id: string) -> intVagon

## TovarService
- getAll() -> insideLoads[]
- createTovar(dto: CreateTovarDto) -> insideLoad
- deleteTovar(id: string) -> insideLoad

## StationService
- getAll() -> stationInside[]
- createStation(dto: CreateStationDto) -> stationInside
- deleteStation(id: string) -> stationInside

## WayService
- getAll() -> wayCode[]
- create(dto: CreateWayDto) -> wayCode
- delete(id: string) -> wayCode

## PrismaService
- extends PrismaClient; connects on module init
