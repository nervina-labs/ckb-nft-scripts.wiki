|  Error Code   | Reason  |
|  ----  | ----  |
| 1  | IndexOutOfBound |
| 2  | ItemMissing |
| 3  | LengthNotEnough |
| 4  | Encoding |
| 5  | IssuerDataInvalid: The data of the issuer cell is invalid, please check the issuer cell data |
| 6  | IssuerCellsCountError: The count of issuer cell error when operating issuer cell or creating class cell |
| 7  | TypeArgsInvalid: Typically this means the type args has an incorrect length or the issuer type args does not meet [TypeId](https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0022-transaction-structure/0022-transaction-structure.md#type-id)|
| 8  | IssuerClassCountError: The class_count filed of issuer cell data is error |
| 9  | IssuerSetCountError: The class_count filed of issuer cell data is error |
| 10  | IssuerCellCannotDestroyed: The issuer cell cannot be destroyed when the class_count or set_count of issuer cell data is not zero |
| 11  | VersionInvalid: The version of the issuer, class, or NFT cell is error |
| 12  | ClassDataInvalid: The data of the class cell is invalid, please check the class cell data |
| 13  | ClassTotalSmallerThanIssued: The total is smaller than the issued quantity|
| 14  | ClassCellsCountError: The count of class cell error when creating class cell or creating NFT cell |
| 15  | ClassIssuedInvalid: The issued field of the class cell data is error |
| 16  | ClassImmutableFieldsNotSame: The immutable fields(total, configure, name and description) of class data have been changed |
| 17  | ClassCellCannotDestroyed: The class cell cannot be destroyed when the issued field of class cell data is not zero |
| 18  | ClassIdIncreaseError: The class id of the class cells are not increased monotonically |
| 19  | NFTDataInvalid: The data of the NFT cell is invalid, please check the NFT cell data |
| 20  | NFTCellsCountError: The count of the NFT cell error when operating the NFT cell |
| 21  | NFTTokenIdIncreaseError: The token id of the NFT cells are not increased monotonically |
| 22  | NFTAndClassConfigureNotSame: The configure of the class cell and the NFT cell are not the same |
| 23  | NFTCharacteristicNotSame: The characteristic of the NFT cell data should not be changed|
| 24  | NFTConfigureNotSame: The configure of the NFT cell data should not be changed|
| 25  | NFTClaimedToUnclaimedError: The NFT state cannot be unclaimed from claimed unless the issuer or class cell has been approved |
| 26  | NFTLockedToUnlockedError: The NFT state cannot be unlocked from locked unless the issuer or class cell has been approved |
| 27  | NFTDisallowClaimed: The NFT cannot be claimed when the configure is not allowed |
| 28  | NFTDisallowLocked: The NFT cannot be locked when the configuration is not allowed |
| 29  | NFTCannotTransferBeforeClaim: The NFT cannot be transferred before being claimed when the configuration is not allowed |
| 30  | NFTCannotTransferAfterClaim: The NFT cannot be transferred after being claimed when the configuration is not allowed |
| 31  | NFTExtInfoLenError: The length of the NFT ext_info is error |
| 32  | NFTExtInfoCannotModify: The ext_info of the NFT cannot be changed |
| 33  | NFTCannotDestroyBeforeClaim: The NFT cannot be destroyed before being claimed when the configuration is not allowed |
| 34  | NFTCannotDestroyAfterClaim: The NFT cannot be destroyed after being claimed when the configuration is not allowed |
| 35  | LockedNFTCannotClaim: The NFT cannot be claimed when the NFT is locked |
| 36  | LockedNFTCannotTransfer: The NFT cannot be transferred when the NFT is locked  |
| 37  | LockedNFTCannotAddExtInfo: The NFT cannot be added ext_info when the NFT is locked  |
| 38  | LockedNFTCannotDestroy: The NFT cannot be destroyed when the NFT is locked  |
| 39  | LockedNFTCannotUpdateCharacteristic: The NFT characteristic cannot be changed when the NFT is locked  |
| 40  | FirstInputWitnessNoneError: The witness of the first input should not be empty when the issuer or the class cell wants to authorize |