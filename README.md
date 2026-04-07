# SimpleAuction
SimpleAuction.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleAuction {
    address public seller;
    uint256 public endTime;
    address public highestBidder;
    uint256 public highestBid;

    constructor(uint256 _durationMinutes) {
        seller = msg.sender;
        endTime = block.timestamp + _durationMinutes * 1 minutes;
    }

    function bid() public payable {
        require(block.timestamp < endTime, "Auction ended");
        require(msg.value > highestBid, "Bid too low");

        if (highestBidder != address(0)) {
            payable(highestBidder).transfer(highestBid);
        }

        highestBidder = msg.sender;
        highestBid = msg.value;
    }

    function endAuction() public {
        require(block.timestamp >= endTime, "Auction not ended yet");
        require(msg.sender == seller, "Only seller can end");
        payable(seller).transfer(highestBid);
    }
}
