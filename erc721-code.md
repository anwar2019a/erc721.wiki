// contracts/GameItem.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "@openzeppelin/contracts/token/ERC721/extensions/ERC721URIStorage.sol";
import "@openzeppelin/contracts/utils/Counters.sol";


contract Paknft is ERC721URIStorage {
    using Counters for Counters.Counter;
    Counters.Counter private _tokenIds;

    constructor() ERC721("Pakistan NFT", "PFT") {}

    function cooknft(address nftplayer, string memory nfttokenurl)
        public
        returns (uint256)
    {
        uint256 newItemId = _tokenIds.current();
        _mint(nftplayer, newItemId);
        _setTokenURI(newItemId, nfttokenurl);

        _tokenIds.increment();
        return newItemId;
    }
}