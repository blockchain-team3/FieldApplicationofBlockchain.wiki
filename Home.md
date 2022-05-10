Welcome to the FieldApplicationofBlockchain wiki!

동작 설명  
### Front  
유저에게 사진을 받아 cloudinary에 업로드함 (사진 제목은 유저 이름)  
cloudinary에 사진이 50개 되면 백엔드에 알려줌  

### Back  
프론트가 사진 50개 되었다고 알려주면 cloudinary로부터 사진 다운로드함  
사진 합침   
합친 사진 cloudinary에 업로드함   
합친 사진과 사진 이름들 web3js로 NFT 민팅  

### Contract  
여태까지 등록된 NFT uri 보여주는 기능   
특정 NFT의 이름 보여주는 기능 (이름은 합친 사진들 이름 == 유저들의 이름의 합)   