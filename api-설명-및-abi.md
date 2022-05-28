1. 엔드포인트  
127.0.0.1:3000/exec (아직 배포 안해서 추후 변경될 예정입니다)  
프론트쪽에서 사진 개수 체크하고 계시다가 49개 되는 순간 저 api 호출해주시면 됩니다.  
따로 리스폰스는 없고, 그냥 별 일 없으면 200 ok 뜰겁니다.  

2. 컨트랙트 method & abi  
프론트에 지금까지 제작된 NFT를 표시해야 합니다. 다음과 같은 두 단계로 진행할 수 있도록 설계했습니다.  
contract.currentNum() 을 호출하시면, 가장 최근에 발행된 NFT 번호가 뜹니다.  
contract.tokenURI(uint256) 을 호출하시면, 인자로 넣은 번호의 NFT의 사진 주소가 뜹니다.  
contract.participants(uint256)을 호출하시면, 인자로 넣은 번호의 NFT의 이름이 뜹니다. 이름은 단순히 희수님 클라우디너리에서 가져온 사진 49개의 이름을 쭉 이어붙이는 식으로 만들었습니다.  
따라서, 만약 currentNum()의 결과가 20이라면, tokenURI()와 participants()에 인자를 1부터 20까지 넣어, 총 20번 호출하면 지금까지 만들어진 모든 NFT의 사진 주소와 각각의 이름을 받을 수 있습니다.  
https://ropsten.etherscan.io/token/0xda78b7b746f961fc3c177579fe8ac70c422240f1#readContract 요기 readContract에서 확인할 수 있습니다.  
`
// currentNum()
{
       constant: true,
       inputs: [],
       name: "currentNum",
       outputs: [{ name: "num", type: "uint256" }],
       type: "function",
 },

// tokenURI()
  {
    constant: true,
    inputs: [{ type: "uint256" }],
    name: "tokenURI",
    outputs: [{ type: "string" }],
    type: "function",
  },

// participants()
  {
    constant: true,
    inputs: [{ type: "uint256" }],
    name: "participants",
    outputs: [{ type: "string" }],
    type: "function",
  },
`
abi는 아마 이정도로 짜면 될 것 같습니다.  
